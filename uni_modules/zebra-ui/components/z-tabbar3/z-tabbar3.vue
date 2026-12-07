<template>
  <scroll-view
    class="tabbar3"
    scroll-x
    :scroll-with-animation="true"
    :scroll-left="state.scrollLeft"
    :style="{ fontSize }"
  >
    <view class="tabbar3-nav" :style="navStyle">
      <!-- Tab 选项 -->
      <view
        v-for="(item, idx) in tabs"
        :key="idx"
        class="tabbar3-item"
        :style="idx ? { marginLeft: gapValue } : null"
        @tap="select(idx)"
      >
        <view
          class="tabbar3-text"
          :class="{ 'item-active': modelValue === idx }"
        >{{ item }}</view>
      </view>

      <!-- 底部横线 -->
      <view
        v-if="tabs.length"
        class="tabbar3-line"
        :style="state.lineStyle"
      ></view>
    </view>
  </scroll-view>
</template>

<script setup>
import { computed, getCurrentInstance, nextTick, onMounted, reactive, watch } from 'vue';
import { getAllRect, getRect } from '../../libs/utils';

const props = defineProps({
  /** 当前选中 Tab 索引 */
  modelValue: {
    type: Number,
    default: 0
  },
  /** Tab 数据数组（字符串） */
  tabs: {
    type: Array,
    default: () => ['Tab 1', 'Tab 2', 'Tab 3']
  },
  /** 文字大小，支持 rpx、px 等 CSS 单位 */
  fontSize: {
    type: String,
    default: '30rpx'
  },
  /** 子项间距，支持 rpx、px 等 CSS 单位；传数字时按 rpx 处理 */
  gap: {
    type: [String, Number],
    default: '0rpx'
  },
  /** 下横线与文字底部的间距，支持 rpx、px 等 CSS 单位；传数字时按 rpx 处理 */
  lineGap: {
    type: [String, Number],
    default: '2rpx'
  }
});

const emit = defineEmits(['update:modelValue', 'change']);

const instance = getCurrentInstance();

const gapValue = computed(() =>
  typeof props.gap === 'number' ? `${props.gap}rpx` : props.gap
);

const lineGapValue = computed(() =>
  typeof props.lineGap === 'number' ? `${props.lineGap}rpx` : props.lineGap
);

// 横线固定贴底（6rpx 高），nav 底部预留「文字与横线间距 + 横线高度」
const navStyle = computed(() => ({
  paddingBottom: `calc(${lineGapValue.value} + 6rpx)`
}));

const state = reactive({
  inited: false,
  scrollLeft: 0,
  lineStyle: {
    width: '0px',
    transform: 'translateX(0)'
  }
});

const getActiveIndex = () => {
  const len = props.tabs.length;
  if (!len) return -1;
  return Math.min(Math.max(props.modelValue, 0), len - 1);
};

const setPosition = () => {
  const shouldAnimate = state.inited;

  nextTick(() => {
    Promise.all([
      getRect(instance, '.tabbar3'),
      getRect(instance, '.tabbar3-nav'),
      getAllRect(instance, '.tabbar3-item'),
      getAllRect(instance, '.tabbar3-text')
    ]).then(([rootRect, navRect, itemRects, textRects]) => {
      const index = getActiveIndex();
      const textRect = textRects && textRects[index];

      // 横线跟随激活项文字
      if (!navRect || !textRect) {
        state.lineStyle = {
          width: '0px',
          transform: 'translateX(0)'
        };
      } else {
        const lineStyle = {
          width: `${textRect.width}px`,
          transform: `translateX(${textRect.left - navRect.left + textRect.width / 2}px) translateX(-50%)`
        };

        if (shouldAnimate) {
          lineStyle.transitionDuration = '0.3s';
        }

        state.lineStyle = lineStyle;
      }

      if (!rootRect || !itemRects || !itemRects.length) {
        return;
      }

      const itemRect = itemRects[index];
      const firstRect = itemRects[0];
      const lastRect = itemRects[itemRects.length - 1];

      if (!itemRect || !firstRect || !lastRect) {
        return;
      }

      const contentWidth = lastRect.left + lastRect.width - firstRect.left;
      const maxScroll = Math.max(contentWidth - rootRect.width, 0);

      // 内容未超出容器时可全部展示，无需滚动居中
      if (maxScroll <= 0) {
        state.scrollLeft = 0;
        return;
      }

      // 将激活项滚动到容器可视区域中间
      const offsetLeft = itemRect.left - firstRect.left;
      const target = offsetLeft - (rootRect.width - itemRect.width) / 2;
      state.scrollLeft = Math.min(Math.max(target, 0), maxScroll);
    });
  });
};

watch(
  () => [props.modelValue, props.tabs, props.fontSize, props.gap],
  setPosition,
  { deep: true }
);

onMounted(() => {
  setPosition();
  nextTick(() => {
    state.inited = true;
  });
});

const select = (index) => {
  if (index >= 0 && index < props.tabs.length) {
    emit('update:modelValue', index);
    emit('change', index);
  }
};
</script>

<style scoped>
.tabbar3 {
  width: 100%;
  white-space: nowrap;
  background: transparent;
  font-size: 30rpx;
}

.tabbar3::-webkit-scrollbar,
.tabbar3 ::-webkit-scrollbar {
  display: none;
  width: 0 !important;
  height: 0 !important;
  background: transparent;
}

.tabbar3-nav {
  position: relative;
  display: flex;
  align-items: center;
  padding: 6rpx 0 8rpx;
  box-sizing: border-box;
}

.tabbar3-item {
  flex: 1 0 auto;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 2;
  text-align: center;
}

.tabbar3-text {
  display: inline-block;
  white-space: nowrap;
  line-height: normal;
  color: var(--z-tabbar3-text-color, var(--z-tabbar2-text-color, #9baacf));
  transition: color 0.3s ease;
}

.item-active {
  color: var(--z-tabbar3-active-text-color, var(--z-tabbar2-active-text-color, var(--zzz-primary, #07c160)));
}

/* 横线独立定位，圆角只作用在 6rpx 高的线条上 */
.tabbar3-line {
  position: absolute;
  bottom: 0;
  left: 0;
  z-index: 1;
  height: 6rpx;
  background: var(--z-tabbar3-line-color, var(--zzz-primary, #07c160));
  border-radius: 3rpx;
  pointer-events: none;
  transition-property: transform, width;
  transition-timing-function: cubic-bezier(0.645, 0.045, 0.355, 1);
}
</style>
