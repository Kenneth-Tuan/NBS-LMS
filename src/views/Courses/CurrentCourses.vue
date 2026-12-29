<script setup>
import { ref, onMounted, computed, reactive, unref, watch } from "vue";
import { useRouter } from "vue-router";
import {
  Tag as ATag,
  Table as ATable,
  Space as ASpace,
  Button as AButton,
  Divider as ADivider,
  Alert as AAlert,
  Empty as AEmpty,
  Select as ASelect,
  Spin as ASpin,
  Pagination as APagination,
} from "ant-design-vue";
import dayjs from "dayjs";
import isSameOrAfter from "dayjs/plugin/isSameOrAfter";
import isSameOrBefore from "dayjs/plugin/isSameOrBefore";

import { RouterName } from "@/enums/appEnums";
import { useUserStore } from "@/stores/user";
import { UserRole } from "@/enums/appEnums";
import CourseFilterBar from "@/components/CourseFilterBar.vue";
import { courseService } from "@/services/course.service";

dayjs.extend(isSameOrAfter);
dayjs.extend(isSameOrBefore);

const router = useRouter();
const userStore = useUserStore();
const loading = ref(false);
const allCourses = ref([]); // Will be populated from dummyCourseData

const currentUser = computed(() => userStore.userProfile);
const isTeacher = computed(
  () => currentUser.value?.userRole === UserRole.Teacher,
);
const isStudent = computed(
  () => currentUser.value?.userRole === UserRole.Student,
);

const canViewPage = computed(() => isTeacher.value || isStudent.value);

// 固定內容欄位：壓到最小寬度，剩餘空間留給課程名稱
const compactColumn = "u-w-1% u-whitespace-nowrap";

const filteredColumns = computed(() => {
  return [
    {
      title: "課程名稱",
      dataIndex: "course_name",
      key: "course_name",
      visible: true,
    },
    {
      title: "課程編號",
      dataIndex: "code",
      key: "code",
      className: compactColumn,
      visible: true,
      customRender: ({ text, record }) => {
        return record.code || "-";
      },
    },
    {
      title: "授課老師名稱",
      dataIndex: "teacher_name",
      key: "teacher_name",
      className: compactColumn,
      visible: unref(isStudent),
    },
    {
      title: "學分",
      dataIndex: "credit",
      key: "credit",
      className: compactColumn,
      sorter: (a, b) => a.credit - b.credit,
      visible: true,
    },
    {
      title: "開課時間",
      dataIndex: "start_date",
      key: "start_date",
      className: compactColumn,
      sorter: (a, b) =>
        dayjs(a.start_date).valueOf() - dayjs(b.start_date).valueOf(),
      visible: false,
    },
    {
      title: "結課時間",
      dataIndex: "end_date",
      key: "end_date",
      className: compactColumn,
      sorter: (a, b) =>
        dayjs(a.end_date).valueOf() - dayjs(b.end_date).valueOf(),
      visible: false,
    },
    {
      title: "上課時間",
      key: "weekly_schedule",
      className: compactColumn,
      customRender: ({ text, record }) => {
        return formatWeeklySchedule(record.weekly_schedule);
      },
      visible: true,
    },
    {
      title: "人數",
      key: "enrollment",
      className: compactColumn,
      customRender: ({ text, record }) => {
        return `${String(record.enrollment_count)} / ${
          record.enrollment_limit
        }`;
      },
      visible: true,
    },
    {
      title: "狀態",
      key: "status",
      className: compactColumn,
      visible: false,
    },
    {
      title: "操作",
      key: "actions",
      className: compactColumn,
      fixed: "right",
      visible: true,
    },
  ].filter((column) => {
    if (column.visible) return true;
    return false;
  });
});

const getCourseStatus = (startDate, endDate) => {
  const now = dayjs();
  const start = dayjs(startDate, "YYYY-MM-DD");
  const end = dayjs(endDate, "YYYY-MM-DD");

  if (!start.isValid() || !end.isValid()) {
    return { text: "日期無效", color: "red" };
  }

  if (now.isBefore(start)) {
    return { text: "尚未開課", color: "cyan" };
  } else if (now.isAfter(end)) {
    return { text: "已結業", color: "blue" };
  } else {
    return { text: "正在進行", color: "green" };
  }
};

const formatWeeklySchedule = (schedule) => {
  if (!schedule || schedule.length === 0) {
    return "未定";
  }
  return schedule
    .map((s) => `${s.week_day} ${s.start_time}-${s.end_time}`)
    .join(", ");
};

const goToCourseManagementHub = (id) => {
  router.push({ name: RouterName.CourseManagementHub, params: { id: id } });
};

const filters = reactive({
  keyword: "",
  teacher: "",
});

const teacherOptions = computed(() => {
  const teachers = new Set();
  allCourses.value.forEach((course) => {
    if (course.teacher_name) {
      teachers.add(course.teacher_name);
    }
  });
  return Array.from(teachers).sort();
});

const handleReset = () => {
  filters.keyword = "";
  filters.teacher = "";
};

const isCourseActive = (course) => {
  const now = dayjs();
  const start = dayjs(course.start_date, "YYYY-MM-DD");
  const end = dayjs(course.end_date, "YYYY-MM-DD");
  return (
    start.isValid() &&
    end.isValid() &&
    now.isSameOrAfter(start, "day") &&
    now.isSameOrBefore(end, "day")
  );
};

const filteredCourses = computed(() => {
  const keyword = (filters.keyword || "").trim().toLowerCase();
  return allCourses.value.filter((course) => {
    const name = (course.course_name || course.name || "").toLowerCase();
    const teacherMatch =
      !filters.teacher || course.teacher_name === filters.teacher;
    return name.includes(keyword) && teacherMatch;
  });
});

// --- 手機版排序與分頁 ---
const MOBILE_PAGE_SIZE = 10;
const sortOptions = [
  { label: "預設排序", value: "default" },
  { label: "開課時間：新到舊", value: "start_date:desc" },
  { label: "開課時間：舊到新", value: "start_date:asc" },
  { label: "學分：多到少", value: "credit:desc" },
  { label: "學分：少到多", value: "credit:asc" },
];
const mobileSort = ref("default");
const mobilePage = ref(1);
const listTop = ref(null);

const sortedCourses = computed(() => {
  if (mobileSort.value === "default") return filteredCourses.value;
  const [field, direction] = mobileSort.value.split(":");
  const toNumber = (course) =>
    field === "credit" ? course.credit : dayjs(course[field]).valueOf();
  const sign = direction === "asc" ? 1 : -1;
  return [...filteredCourses.value].sort(
    (a, b) => (toNumber(a) - toNumber(b)) * sign,
  );
});

const pagedCourses = computed(() => {
  const start = (mobilePage.value - 1) * MOBILE_PAGE_SIZE;
  return sortedCourses.value.slice(start, start + MOBILE_PAGE_SIZE);
});

watch([() => filters.keyword, () => filters.teacher, mobileSort], () => {
  mobilePage.value = 1;
});

const handleMobilePageChange = (page) => {
  mobilePage.value = page;
  listTop.value?.scrollIntoView({ behavior: "smooth", block: "start" });
};

onMounted(async () => {
  if (!canViewPage.value) return;

  try {
    loading.value = true;
    const courses = await courseService.getCurrentTermCourses(
      currentUser.value.userRole,
    );
    allCourses.value = courses;
    loading.value = false;
  } catch (error) {
    console.error(error);
    loading.value = false;
  }
});
</script>

<template>
  <div
    v-if="canViewPage"
    class="u-w-full u-bg-white u-rounded-16px u-p-6 u-shadow-lg"
  >
    <h1 class="u-text-2xl u-font-bold u-mb-4 u-c-gray-700">本期課程</h1>

    <ADivider class="u-my-4" />

    <CourseFilterBar
      v-model:modelValueKeyword="filters.keyword"
      v-model:modelValueTeacher="filters.teacher"
      :teacher-options="teacherOptions"
    />

    <!-- 桌機版 Table -->
    <div class="u-hidden lg:u-block">
      <ATable
        :columns="filteredColumns"
        :data-source="filteredCourses"
        row-key="id"
        :loading="loading"
        :pagination="{ pageSize: 10, hideOnSinglePage: true }"
        bordered
        size="large"
        class="u-w-full u-overflow-x-auto"
      >
        <template #bodyCell="{ column, record }">
          <template v-if="column.key === 'course_name'">
            <div class="u-min-w-10em u-break-words">
              <span>{{ record.course_name || record.name }}</span>
              <ATag
                v-if="isStudent && record.is_audit"
                color="orange"
                class="u-ml-2"
              >
                旁聽
              </ATag>
            </div>
          </template>
          <template v-else-if="column.key === 'actions'">
            <ASpace>
              <AButton
                type="primary"
                size="small"
                @click="goToCourseManagementHub(record.course_id)"
              >
                詳細内容
              </AButton>
            </ASpace>
          </template>
          <!-- <template v-else-if="column.key === 'start_date'">
            {{ dayjs(record.start_date).format("YYYY-MM-DD") }}
          </template>
          <template v-else-if="column.key === 'end_date'">
            {{ dayjs(record.end_date).format("YYYY-MM-DD") }}
          </template> -->
          <!-- <template v-else-if="column.key === 'status'">
            <ATag
              :color="getCourseStatus(record.start_date, record.end_date).color"
            >
              {{ getCourseStatus(record.start_date, record.end_date).text }}
            </ATag>
          </template> -->
        </template>
        <template #emptyText>
          <AEmpty description="沒有符合條件的本期課程。" />
        </template>
      </ATable>
    </div>

    <!-- 手機版 卡片列表 -->
    <div ref="listTop" class="lg:u-hidden u-scroll-mt-4rem">
      <ASelect
        v-model:value="mobileSort"
        :options="sortOptions"
        aria-label="排序方式"
        size="large"
        class="u-w-full u-mb-3"
      />

      <ASpin :spinning="loading">
        <AEmpty
          v-if="!loading && pagedCourses.length === 0"
          description="沒有符合條件的本期課程。"
        />

        <div
          v-for="course in pagedCourses"
          :key="course.course_id"
          class="u-mb-3 u-rounded u-border u-p-4 u-bg-white u-shadow-gls-base"
        >
          <div
            class="u-font-medium u-text-lg u-text-gray-600 u-break-words u-mb-3"
          >
            {{ course.course_name || course.name }}
            <span v-if="course.code" class="u-text-gray-500">
              [{{ course.code }}]
            </span>
            <ATag
              v-if="isStudent && course.is_audit"
              color="orange"
              class="u-ml-2"
            >
              旁聽
            </ATag>
          </div>

          <div class="u-text-sm u-text-gray-600 u-space-y-1">
            <div v-if="isStudent">
              授課老師：{{ course.teacher_name || "未指定" }}
            </div>
            <div>學分：{{ course.credit }}</div>
            <div>
              上課時間：{{ formatWeeklySchedule(course.weekly_schedule) }}
            </div>
            <div>
              人數：{{ course.enrollment_count }} /
              {{ course.enrollment_limit }}
            </div>
          </div>

          <div class="u-flex u-justify-end u-mt-4">
            <AButton
              type="primary"
              @click="goToCourseManagementHub(course.course_id)"
            >
              詳細内容
            </AButton>
          </div>
        </div>
      </ASpin>

      <div class="u-flex u-justify-center u-mt-4">
        <APagination
          :current="mobilePage"
          :page-size="MOBILE_PAGE_SIZE"
          :total="sortedCourses.length"
          :show-size-changer="false"
          show-less-items
          hide-on-single-page
          @change="handleMobilePageChange"
        />
      </div>
    </div>
  </div>

  <AAlert
    v-else
    message="權限不足"
    description="您沒有權限查看此頁面。此功能僅供教師、學生及系統建立者使用。"
    type="warning"
    show-icon
  />
</template>
