<template>
  <view class="asc" :style="{ width: width, height: height, perspective: perspective + 'px' , backgroundColor : backgroundColor, overflow: isOverflowHidden ? 'hidden' : 'visible' }">
    <!-- 3D 场景 -->
    <view
      class="asc__stage"
      @touchstart="onTouchStart"
      @touchmove="onTouchMove"
      @touchend="onTouchEnd"
      @touchcancel="onTouchEnd"
    >
      <view class="asc__cube">
        <view
          v-for="(item, index) in list"
          :key="index"
          class="asc__face"
          :style="faceStyle(index)"
          @click="onFaceClick(index)"
        >
          <slot name="slide" :item="item" :index="index" :active="index === currentIndex">
            <view class="asc__face-default">Slide {{ index + 1 }}</view>
          </slot>
        </view>
      </view>
    </view>
    <!-- 指示器 -->
    <view v-if="showIndicators" class="asc__dots">
      <view
        v-for="(item, index) in list"
        :key="index"
        class="asc__dot"
        :class="{ 'asc__dot--active': index === currentIndex }"
        @click="slideTo(index)"
      />
    </view>
  </view>
</template>

<script>
export default {
  name: 'ZSwiperCube',
  props: {
    // 数据源：数组每一项对应立方体的一个面（一页），只用于循环渲染每个面和计算总页数
    list: { type: Array, default: () => [] },
    // 当前页索引，支持 v-model；外部修改后会驱动立方体旋转到对应面
    modelValue: { type: Number, default: 0 },
    // 组件容器宽度，任意 CSS 单位，如 '100%'、'100vw'、'750rpx'
    width: { type: String, default: '100%' },
    // 组件容器高度，任意 CSS 单位，如 '400px'、'100vh'
    height: { type: String, default: '400px' },
    // 容器背景色，立方体旋转过程中面与面之间露出的底色
    backgroundColor: { type: String, default: 'var(--z-background)' },
    // 是否裁剪超出容器的部分；3D 旋转时内容会超出容器，默认 true 保证"一屏一页"
    isOverflowHidden: { type: Boolean, default: true },
    // 翻页动画时长，单位 ms
    duration: { type: Number, default: 500 },
    // 是否显示底部指示点，点击指示点可跳转到对应页
    showIndicators: { type: Boolean, default: false },
    // 3D 透视距离，单位 px；数值越小"近大远小"的立体感越强，越大越接近平面
    perspective: { type: Number, default: 1200 },
    // 触发翻页所需的最小横向拖动距离，单位 px；小于该值松手会回弹到当前页
    swipeThreshold: { type: Number, default: 50 },
    // 判定"横向滑动"的最大角度，单位 度；手指滑动方向与水平线的夹角超过该值即视为纵向滑动，交给内部内容自己滚动
    directionAngle: { type: Number, default: 30 },
    // 是否允许手势左右滑动翻页；设为 false 时手势不生效，只能通过 v-model（如 tabbar、按钮）切换页面
    swipeable: { type: Boolean, default: false }
  },
  emits: ['update:modelValue', 'change'],
  data() {
    return {
      currentIndex: this.modelValue,
      // 触摸状态
      startX: 0,
      startY: 0,
      curX: 0,
      curY: 0,
      touching: false,
      isHorizontal: false,
      dragOffset: 0, // 拖拽偏移量(px)，正值=向右拖
      animating: false,
      size: 0,       // 容器宽度
      viewHeight: 0, // 容器高度
      ready: false   // 首次测量完成前不做过渡，避免初始化时出现缩放动画
    }
  },
  computed: {
    // 拖拽过程中跟随手指的额外旋转角度（度）
    // 不再旋转整个立方体，而是把旋转量均摊到每个面上，
    // 保证"当前面"自身的 transform 永远是 rotateY(0)，避免 WebView 对
    // 自身 90°/270° 旋转的 3D 层做命中检测时把点击吞掉
    dragAngle() {
      if (this.isHorizontal && this.size) {
        return (this.dragOffset / this.size) * 90
      }
      return 0
    },
    // 反向缩放比例：抵消 3D 透视放大，使 face 内容不会超出容器被 overflow 裁剪
    // 推导：视觉尺寸 = W * scale * perspective / (perspective - half*scale) = W
    // 解得 scale = perspective / (perspective + half)
    faceScale() {
      if (!this.size) return 1
      const half = this.size / 2
      return this.perspective / (this.perspective + half)
    }
  },
  watch: {
    modelValue(val) {
      if (val !== this.currentIndex) this.slideTo(val)
    },
    currentIndex(val) {
      this.$emit('update:modelValue', val)
      this.$emit('change', val)
    }
  },
  mounted() {
    this.$nextTick(this.measure)
    setTimeout(() => { if (!this.size) this.measure() }, 200)
  },
  methods: {
    measure() {
      uni.createSelectorQuery().in(this)
        .select('.asc__stage')
        .boundingClientRect((r) => {
          if (r) {
            this.size = r.width
            this.viewHeight = r.height
            // 首次尺寸用 0ms 直接生效，之后再开启过渡，避免初始化时出现缩放动画
            this.$nextTick(() => { this.ready = true })
          }
        })
        .exec()
    },

    // 每个 slide 固定在立方体的某个面上
    // scale 缩小 face 抵消透视放大，translateZ 也要乘 scale 保持面贴合
    // transform 从右往左：scale → translateZ(half*scale) → rotateY
    // 先缩小 face，再推到缩小后的立方体表面，再翻面 → 面之间无缝贴合
    faceStyle(index) {
      const half = this.size ? this.size / 2 : 0
      // 相对当前页的角度：当前页恒为 0°，其余面按 90° 倍数分布在立方体四周
      // （等价于原先"旋转整个 cube"，但当前面不再带 90°/270° 的自旋）
      const angle = (index - this.currentIndex) * 90 + this.dragAngle
      const isActive = index === this.currentIndex
      const diff = Math.abs(index - this.currentIndex)
      const scale = this.faceScale
      return {
        transform: `rotateY(${angle}deg) translateZ(${half * scale}px) scale(${scale})`,
        // 拖拽时去掉过渡让面跟手；松手回弹/翻页时按 duration 过渡
        transitionDuration: this.ready && !this.touching ? this.duration + 'ms' : '0ms',
        pointerEvents: isActive ? 'auto' : 'none',
        visibility: diff <= 2 ? 'visible' : 'hidden',
        backfaceVisibility: 'hidden',
        WebkitBackfaceVisibility: 'hidden'
      }
    },

    onTouchStart(e) {
      // 关闭手势翻页时，完全不介入触摸事件
      if (!this.swipeable || this.animating || !e.touches || !e.touches[0]) return
      const t = e.touches[0]
      this.startX = t.pageX
      this.startY = t.pageY
      this.curX = t.pageX
      this.curY = t.pageY
      this.touching = true
      this.isHorizontal = false
      this.dragOffset = 0
    },

    onTouchMove(e) {
      if (!this.swipeable || !this.touching || this.animating || !e.touches || !e.touches[0]) return
      const t = e.touches[0]
      this.curX = t.pageX
      this.curY = t.pageY
      const dx = this.curX - this.startX
      const dy = this.curY - this.startY

      // 首次移动判定方向
      if (!this.isHorizontal && (Math.abs(dx) > 8 || Math.abs(dy) > 8)) {
        const ang = (Math.atan2(Math.abs(dy), Math.abs(dx)) * 180) / Math.PI
        if (ang < this.directionAngle) {
          this.isHorizontal = true
        } else {
          // 垂直滑动 → 放弃，让内部滚动
          this.touching = false
          return
        }
      }

      if (this.isHorizontal) {
        if (e.cancelable) e.preventDefault()
        let offset = dx
        // 边界弹性
        if ((this.currentIndex === 0 && offset > 0) ||
            (this.currentIndex === this.list.length - 1 && offset < 0)) {
          offset = offset * 0.3
        }
        this.dragOffset = offset
      }
    },

    onTouchEnd() {
      if (!this.swipeable || !this.touching) return
      if (this.isHorizontal) {
        const dx = this.curX - this.startX
        if (Math.abs(dx) > this.swipeThreshold) {
          if (dx > 0) this.goPrev()
          else this.goNext()
        } else {
          this.dragOffset = 0 // 回弹
        }
      }
      this.touching = false
      this.isHorizontal = false
      this.dragOffset = 0
    },

    onFaceClick(index) {
      if (index !== this.currentIndex) this.slideTo(index)
    },

    goPrev() {
      if (this.currentIndex > 0) this.animateTo(this.currentIndex - 1)
      else this.dragOffset = 0
    },

    goNext() {
      if (this.currentIndex < this.list.length - 1) this.animateTo(this.currentIndex + 1)
      else this.dragOffset = 0
    },

    slideTo(index) {
      if (this.animating || index === this.currentIndex) return
      if (index < 0 || index >= this.list.length) return
      this.animateTo(index)
    },

    animateTo(index) {
      this.animating = true
      this.dragOffset = 0
      this.isHorizontal = false
      this.currentIndex = index
      setTimeout(() => { this.animating = false }, this.duration + 50)
    }
  }
}
</script>

<style scoped>
.asc {
  position: relative;
  /* background-color: var(--greyLight-1); */
}

/* 3D 舞台 */
.asc__stage {
  position: relative;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
}

/* 立方体容器：只负责建立 3D 上下文，旋转量由每个面自己承担 */
.asc__cube {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
  transition-property: transform;
  transition-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  will-change: transform;
}

/* 立方体的每个面 */
.asc__face {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
  transform-style: preserve-3d;
  transition-property: transform;
  transition-timing-function: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  will-change: transform;
}

.asc__face-default {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48px;
  color: #fff;
  background: #1989fa;
}

/* 指示器 */
.asc__dots {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
  z-index: 10;
}

.asc__dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  transition: all 0.3s;
}

.asc__dot--active {
  width: 24px;
  border-radius: 4px;
  background: #fff;
}
</style>
