<script setup>
import { ref, onMounted, computed, reactive } from "vue";
import { useRouter } from "vue-router";
import {
  Tag as ATag,
  Table as ATable,
  Space as ASpace,
  Button as AButton,
  Divider as ADivider,
  Select as ASelect,
  Spin as ASpin,
  Empty as AEmpty,
  Pagination as APagination,
  Modal,
  message,
} from "ant-design-vue";
import dayjs from "dayjs";
import { storeToRefs } from "pinia";

import { RouterName, UserRole } from "@/enums/appEnums";
import { useUserStore } from "@/stores/user";
import CourseFilterBar from "@/components/CourseFilterBar.vue";
import { courseService } from "@/services/course.service";
import { useCourseStore } from "@/stores/course";

// 響應式判斷

const courseStore = useCourseStore();
const { getCoursesHandler, filters, pagination } = courseStore;
const { teacherOptions, filteredCourseData, loading } =
  storeToRefs(courseStore);

const router = useRouter();
const userStore = useUserStore();

// 固定內容欄位：壓到最小寬度，剩餘空間留給課程名稱
const compactColumn = "u-w-1% u-whitespace-nowrap";

const columns = ref([
  {
    title: "課程名稱",
    dataIndex: "name",
    key: "name",
  },
  {
    title: "課程代碼",
    dataIndex: "code",
    key: "code",
    className: compactColumn,
    customRender: ({ record }) => record.code || "-",
  },
  {
    title: "授課老師名稱",
    dataIndex: "teacher",
    key: "teacher",
    className: compactColumn,
    customRender: ({ text, record }) => {
      return record.teacher || "未指定";
    },
  },
  {
    title: "學分",
    dataIndex: "credit",
    key: "credit",
    className: compactColumn,
    sorter: (a, b) => a.credit - b.credit,
  },
  {
    title: "開課時間",
    dataIndex: "start_date",
    key: "start_date",
    className: compactColumn,
    customRender: ({ text, record }) => {
      return dayjs(record.start_date).format("YYYY-MM-DD");
    },
    sorter: (a, b) =>
      dayjs(a.start_date).valueOf() - dayjs(b.start_date).valueOf(),
  },
  {
    title: "結課時間",
    dataIndex: "end_date",
    key: "end_date",
    className: compactColumn,
    customRender: ({ text, record }) => {
      return dayjs(record.end_date).format("YYYY-MM-DD");
    },
    sorter: (a, b) => dayjs(a.end_date).valueOf() - dayjs(b.end_date).valueOf(),
  },
  {
    title: "上課時間",
    key: "weekly_schedule",
    className: compactColumn,
    customRender: ({ text, record }) => {
      return formatWeeklySchedule(record.weekly_schedule);
    },
  },
  {
    title: "人數",
    key: "enrollment",
    className: compactColumn,
    customRender: ({ text, record }) => {
      return `${String(record.enrolled_count)} / ${record.enrollment_limit}`;
    },
    // sorter: (a, b) =>
    //   a.enrolled_count / a.enrollment_limit -
    //   b.enrolled_count / b.enrollment_limit,
  },
  {
    title: "狀態",
    key: "status",
    className: compactColumn,
  },
  {
    title: "操作",
    key: "actions",
    className: compactColumn,
    fixed: "right",
  },
]);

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

const goToEditCourse = (id) => {
  router.push({ name: RouterName.UpdateCourse, params: { id } });
};

const pageTitle = computed(() => {
  switch (userStore.userProfile?.userRole) {
    case UserRole.Creator:
    case UserRole.Admin:
    case UserRole.Manager:
      return "課程總覽";
    case UserRole.Teacher:
      return "開課記錄";
    case UserRole.Student:
      return "修課記錄";
    default:
      return "課程列表";
  }
});

const canDeleteCourse = computed(() => {
  return (
    userStore.userProfile?.userRole === UserRole.Creator ||
    userStore.userProfile?.userRole === UserRole.Admin
  );
});

const deleteCourseHandler = async (course_id) => {
  Modal.confirm({
    title: "確認刪除",
    content: "刪除後將無法恢復，確認刪除？",
    okText: "刪除",
    cancelText: "取消",
    okType: "danger",
    onOk: async () => {
      try {
        const success = await courseService.deleteCourse(course_id);

        if (success) {
          message.success("課程刪除成功");
          // 重新載入課程資料
          await getCoursesHandler();
        } else {
          message.error("課程刪除失敗");
        }
      } catch (error) {
        console.error("刪除課程時發生錯誤:", error);
        message.error("刪除課程時發生錯誤");
      }
    },
    onCancel() {
      // 取消刪除，不做任何動作
    },
  });
};

// 手機版排序選項；桌機版由表頭排序，兩者共用 currentSorter
const sortOptions = [
  { label: "開課時間：新到舊", value: "start_date:descend" },
  { label: "開課時間：舊到新", value: "start_date:ascend" },
  { label: "結課時間：新到舊", value: "end_date:descend" },
  { label: "結課時間：舊到新", value: "end_date:ascend" },
  { label: "學分：多到少", value: "credit:descend" },
  { label: "學分：少到多", value: "credit:ascend" },
];

const currentSorter = ref({ field: "start_date", order: "descend" });

const mobileSort = computed({
  get: () =>
    currentSorter.value.order
      ? `${currentSorter.value.field}:${currentSorter.value.order}`
      : "start_date:descend",
  set: (value) => {
    const [field, order] = value.split(":");
    currentSorter.value = { field, order };
    pagination.current = 1;
    getCoursesHandler(pagination, currentSorter.value);
  },
});

const listTop = ref(null);

async function handleMobilePageChange(page, pageSize) {
  pagination.current = page;
  pagination.pageSize = pageSize;
  await getCoursesHandler(pagination, currentSorter.value);
  listTop.value?.scrollIntoView({ behavior: "smooth", block: "start" });
}

function handleTableChange(tablePagination, tableFilters, sorter) {
  currentSorter.value = { field: sorter.field, order: sorter.order };
  getCoursesHandler(tablePagination, sorter);
}

onMounted(async () => {
  await getCoursesHandler();
  // Initial sort by start_date if needed
  // courseData.value.sort((a, b) => dayjs(a.start_date).valueOf() - dayjs(b.start_date).valueOf());
});
</script>

<template>
  <div
    class="u-w-full u-bg-white u-rounded-16px u-p-6 u-shadow-lg u-overflow-x-hidden"
  >
    <h1 class="u-text-2xl u-font-bold u-mb-4 u-c-gray-700">
      {{ pageTitle }}
    </h1>

    <ADivider class="u-my-4" />

    <CourseFilterBar
      v-model:modelValueKeyword="filters.keyword"
      v-model:modelValueTeacher="filters.teacher"
      :teacher-options="teacherOptions"
    />

    <!-- 桌機版 Table -->
    <div class="u-hidden lg:u-block">
      <ATable
        :columns="columns"
        :data-source="filteredCourseData"
        row-key="id"
        :loading="loading"
        :pagination="pagination"
        bordered
        size="small"
        class="u-overflow-x-auto"
        @change="handleTableChange"
      >
        <template #bodyCell="{ column, record }">
          <template v-if="column.key === 'name'">
            <div class="u-min-w-10em u-break-words">{{ record.name }}</div>
          </template>
          <template v-else-if="column.key === 'status'">
            <ATag
              :color="getCourseStatus(record.start_date, record.end_date).color"
            >
              {{ getCourseStatus(record.start_date, record.end_date).text }}
            </ATag>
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
              <AButton
                v-if="record.edit_permission"
                type="default"
                size="small"
                @click="goToEditCourse(record.course_id)"
              >
                編輯
              </AButton>
              <AButton
                v-if="canDeleteCourse"
                danger
                size="small"
                @click="deleteCourseHandler(record.course_id)"
              >
                刪除
              </AButton>
            </ASpace>
          </template>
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
          v-if="!loading && filteredCourseData.length === 0"
          description="本頁沒有符合條件的課程"
        />

        <div
          v-for="course in filteredCourseData"
          :key="course.id"
          class="u-mb-3 u-rounded u-border u-p-4 u-bg-white u-shadow-gls-base"
        >
          <div class="u-flex u-justify-between u-items-start u-mb-3">
            <div
              class="u-font-medium u-text-lg u-text-gray-600 u-min-w-0 u-break-words"
            >
              {{ course.name }}
              <span v-if="course.code" class="u-text-gray-500">
                [{{ course.code }}]
              </span>
            </div>
            <ATag
              :color="getCourseStatus(course.start_date, course.end_date).color"
            >
              {{ getCourseStatus(course.start_date, course.end_date).text }}
            </ATag>
          </div>

          <div class="u-text-sm u-text-gray-600 u-space-y-1">
            <div>
              授課老師：{{
                course.instructor_name || course.teacher || "未指定"
              }}
            </div>
            <div>學分：{{ course.credit }}</div>
            <div>
              開課時間：{{ dayjs(course.start_date).format("YYYY-MM-DD") }}
            </div>
            <div>
              結課時間：{{ dayjs(course.end_date).format("YYYY-MM-DD") }}
            </div>
            <div>
              人數：{{ course.enrolled_count }} / {{ course.enrollment_limit }}
            </div>
            <div
              v-if="course.weekly_schedule && course.weekly_schedule.length > 0"
            >
              上課時間：{{ formatWeeklySchedule(course.weekly_schedule) }}
            </div>
          </div>

          <div class="u-flex u-justify-end u-gap-2 u-mt-4">
            <AButton
              type="primary"
              size="small"
              @click="goToCourseManagementHub(course.course_id)"
            >
              詳細内容
            </AButton>
            <AButton
              v-if="course.edit_permission"
              type="default"
              size="small"
              @click="goToEditCourse(course.course_id)"
            >
              編輯
            </AButton>
            <AButton
              v-if="canDeleteCourse"
              danger
              size="small"
              @click="deleteCourseHandler(course.course_id)"
            >
              刪除
            </AButton>
          </div>
        </div>
      </ASpin>

      <div class="u-flex u-justify-center u-mt-4">
        <APagination
          :current="pagination.current"
          :page-size="pagination.pageSize"
          :total="pagination.total"
          :disabled="loading"
          :show-size-changer="false"
          show-less-items
          hide-on-single-page
          @change="handleMobilePageChange"
        />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
