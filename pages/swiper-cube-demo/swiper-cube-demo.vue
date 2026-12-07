<template>
  <z-config-provider :theme="theme">
    <view class="demo-page">
        <z-swiper-cube
          v-model="activeIndex2"
          :page-count="tabbarIcon.length"
          width="100vw"
          height="100vh"
          :swipeable="false"
          @change="onChange2"
        >
          <template #slide="{ index }">
            <scroll-view
                style="height: 100vh;"
              scroll-y
            >
                  <fieldPage v-if="index === 0" />
                  <dialogPage v-else-if="index === 1" />
                  <cascaderPage v-else-if="index === 2" />
                  <buttonPage v-else-if="index === 3" />
                  <cellPage v-else-if="index === 4" />
            </scroll-view>
          </template>
        </z-swiper-cube>
        
        <z-tabbar
          v-model="active"
          float
          background
          animate
          @change="tabbarChange"
        >
          <z-tabbar-item v-for="(item, index) in tabbarIcon" :key="index">
            <template #icon="props">
              <z-icon
                class-prefix="zebra-icon"
                :custom-style="{ 'font-weight': 'bold' }"
                :name="props.active ? item.active : item.inactive"
              />
            </template>
            {{ item.name }}
          </z-tabbar-item>
        </z-tabbar>
    </view>
  </z-config-provider>
</template>

<script>
import { computed } from 'vue'
// @ts-ignore
import { useThemeStore } from '@/store'
import buttonPage from '@/pages/button/button.vue'
import cellPage from '@/pages/cell/cell.vue'
import dialogPage from '@/pages/dialog/dialog.vue'
import fieldPage from '@/pages/field/field.vue'
import cascaderPage from '@/pages/cascader/cascader.vue'

export default {
  components: { buttonPage, cellPage, dialogPage, fieldPage, cascaderPage },
  setup() {
    // 页面根节点也需要主题容器，否则 cube 的 var(--z-background-2)
    // 只会取到 :root/page 上的浅色值，深色模式下旋转时仍会露出白底
    const store = useThemeStore()
    return {
      theme: computed(() => store.theme)
    }
  },
  data() {
    return {
        activeIndex2: 0,
        active: 0,
        tabbarIcon : [
            {
            name: '第一',
            active: 'base-a',
            inactive: 'base'
            },
            {
            name: '第二',
            active: 'form-a',
            inactive: 'form-i'
            },
            {
            name: '第三',
            active: 'feedback-a',
            inactive: 'feedback'
            },
            {
            name: '第四',
            active: 'show-a',
            inactive: 'show'
            },
            {
            name: '第五',
            active: 'navigation-a',
            inactive: 'navigation'
            }
        ],
    }
  },
  onLoad() {
  },
  methods: {
    onChange2(index) {
      console.log('demo2 change:', index)
      this.active = index;
    },
    tabbarChange(e){
        console.log('切换导航栏', e)
        this.activeIndex2 = e;
    }
  }
}
</script>

<style scoped>
.demo-page {
  box-sizing: border-box;
}

</style>
