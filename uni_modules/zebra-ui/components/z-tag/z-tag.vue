<template>
  <z-transition
    :show="props.show"
    :name="props.closeable ? 'fade' : ''"
    :custom-style="transitionStyle"
  >
    <view :style="getStyle" :class="bem([classes, type])">
      <slot></slot>
      <template v-if="closeable">
        <z-icon
          name="close"
          :color="closeIconStyle"
          :custom-style="{ 'margin-left': '4rpx' }"
          :custom-class="[HAPTICS_FEEDBACK]"
          @click.stop="onClose"
        />
      </template>
    </view>
  </z-transition>
</template>
<script lang="ts" setup>
import { type PropType, computed } from 'vue'
import {
  truthProp,
  makeStringProp,
  createNamespace,
  HAPTICS_FEEDBACK,
  useComponentName
} from '../../libs/utils'
import zIcon from '../z-icon/z-icon.vue'
import zTransition from '../z-transition/z-transition.vue'
import type { TagType, TagSize } from './types'
const [name, bem] = createNamespace('tag')
useComponentName(name)
const props = defineProps({
  size: String as PropType<TagSize>,
  mark: Boolean,
  show: truthProp,
  type: makeStringProp<TagType>('default'),
  color: String,
  plain: Boolean,
  round: Boolean,
  textColor: String,
  closeable: Boolean,
  noneBorder: Boolean
})
const emit = defineEmits(['close'])
const onClose = (event: MouseEvent) => {
  emit('close', event)
}

//关闭图标的样式
const closeIconStyle = computed(()=>{
    if(props.plain === true || props.noneBorder === true){
        return  'var(--z-tag-close-icon-plain-color)';
    }else{
        return 'var(--z-tag-close-icon-color)';
    }
})

// 颜色映射，和scss变量一一对应
// const textColorMap: Record<TagType, string> = {
//   default: 'var(--z-tag-default-color)',
//   //镂空样式、无边框样式，采用更光亮的绿色
//   primary: 'var(--z-tag-primary-light-color)',
//   danger: 'var(--z-tag-danger-color)',
//   success: 'var(--z-tag-success-color)',
//   warning: 'var(--z-tag-warning-color)'
// }

// 颜色映射，和scss变量一一对应
const bgColorMap: Record<TagType, string> = {
  default: 'var(--z-tag-default-color)',
  primary: 'var(--z-tag-primary-color)',
  danger: 'var(--z-tag-danger-color)',
  success: 'var(--z-tag-success-color)',
  warning: 'var(--z-tag-warning-color)'
}

const getStyle = computed(() => {
  // noneBorder 最高优先级
  if (props.noneBorder) {
    // textColor > props.color > type对应的主题色
    const textColorVal = props.textColor || props.color || bgColorMap[props.type]
    return {
      color: textColorVal,
      background: 'transparent'
    }
  }
  if (props.plain) {
    return {
      color: props.textColor || props.color || bgColorMap[props.type],
      borderColor: props.color || bgColorMap[props.type]
    }
  }
  return {
    color: props.textColor,
    background: props.color || bgColorMap[props.type]
  }
})

const classes = computed(() => {
  const classes: Record<string, unknown> = {
    mark: props.mark,
    plain: props.plain && !props.noneBorder, // noneBorder开启，plain类直接失效
    round: props.round,
    'none-border': props.noneBorder
  }
  if (props.size) {
    classes[props.size] = props.size
  }
  return classes
})

const transitionStyle = computed(() => {
  const styles = {
    display: 'inline-flex'
  }
  return { ...styles }
})
</script>


<script lang="ts">
export default {
  name: 'ZTag',
  options: {
    virtualHost: true
  }
}
</script>
<style lang="scss" scoped>
.z-tag {
  position: relative;
  display: inline-flex;
  align-items: center;
  padding: var(--z-tag-padding);
  font-size: var(--z-tag-font-size);
  line-height: var(--z-tag-line-height);
  color: var(--z-tag-text-color);
  border-radius: var(--z-tag-radius);
  box-shadow: var(--z-tag-shadow);

  &--default {
    background: var(--z-tag-default-color);

    &.z-tag--plain {
      color: var(--z-tag-default-color);
    }
  }

  &--danger {
    background: var(--z-tag-danger-color);

    &.z-tag--plain {
      color: var(--z-tag-danger-color);
    }
  }

  &--zzz-primary {
    background: var(--z-tag-primary-color);

    &.z-tag--plain {
      color: var(--z-tag-primary-color);
    }
  }

  &--success {
    background: var(--z-tag-success-color);

    &.z-tag--plain {
      color: var(--z-tag-success-color);
    }
  }

  &--warning {
    background: var(--z-tag-warning-color);

    &.z-tag--plain {
      color: var(--z-tag-warning-color);
    }
  }

  &--plain {
    background: var(--z-tag-plain-background);
    border-color: currentcolor;

    &::before {
      position: absolute;
      inset: 0;
      pointer-events: none;
      content: '';
      border: 2rpx solid;
      border-color: inherit;
      border-radius: inherit;
    }
  }

  // 新增 none‑border 样式：清除plain伪元素边框，背景已经js设置transparent
  &.z-tag--none-border {
    &::before {
      border: none !important;
    }
  }

  &--medium {
    padding: var(--z-tag-medium-padding);
  }

  &--large {
    padding: var(--z-tag-large-padding);
    font-size: var(--z-tag-large-font-size);
    border-radius: var(--z-tag-large-radius);
  }

  &--mark {
    border-radius: 0 var(--z-tag-round-radius) var(--z-tag-round-radius) 0;

    &::after {
      display: block;
      width: 4rpx;
      content: '';
    }
  }

  &--round {
    border-radius: var(--z-tag-round-radius);
  }
}
</style>