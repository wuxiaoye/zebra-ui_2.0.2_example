<template>
  <DemoPage title="Tabbar">
    <view class="demo-tabbar">
        
      <view class="py-10 px-10 mb-20">
          <view class="py-20 pl-20" style="color: var(--greyDark);">新式样式 z-tabbar2</view>
          <z-tabbar2 v-model="activeTabbar2"  :tabs="['全部评论', '段评']" />
          
          <view class="w-100 h-40"></view>
          <z-tabbar2 v-model="activeTabbar3"  :tabs="['首页', '分类', '购物车', '我的', 'Tab 5']"  @change="change_tabbar2"/>
      </view>

      <view class="py-10 px-10 mb-20">
          <view class="py-20 pl-20" style="color: var(--greyDark);">新式样式 z-tabbar3</view>
          <z-tabbar3 v-model="activeTabbar2"  :tabs="['全部评论', '段评']" />
          
          <view class="w-100 h-40"></view>
          <z-tabbar3 v-model="activeTabbar3"  :tabs="['首页', '分类', '购物车', '我的', 'Tab 5']"  @change=""/>

          
          <view class="py-20 pl-20" style="color: var(--greyDark);"> 横向滚动，自动居中，可以自定义文字之间间距，自定义下横线与文字底部的距离</view>

          <z-tabbar3 v-model="nav_active" :tabs="[ '玄幻', '奇幻', '仙侠', '都市', '历史', '悬疑', '轻小说', '无限流', '军事', '游戏', '体育', '科幻',  '武侠' , '现实']" gap="20rpx" lineGap="6rpx"></z-tabbar3>
      </view>
        
      <demo-block title="基础用法 + 不要边框">
        <z-tabbar :fixed="false" v-model="active" :border="false">
          <z-tabbar-item icon="home">首页</z-tabbar-item>
          <z-tabbar-item icon="search">搜索</z-tabbar-item>
          <z-tabbar-item icon="bell">消息</z-tabbar-item>
          <z-tabbar-item icon="setting">设置</z-tabbar-item>
        </z-tabbar>
      </demo-block>
      
      <demo-block title="通过名称匹配">
        <z-tabbar :fixed="false" v-model="activeName">
          <z-tabbar-item name="home" icon="home"> 标签 </z-tabbar-item>
          <z-tabbar-item name="search" icon="search"> 标签 </z-tabbar-item>
          <z-tabbar-item name="friends" icon="bell"> 标签 </z-tabbar-item>
          <z-tabbar-item name="setting" icon="setting"> 标签 </z-tabbar-item>
        </z-tabbar>
      </demo-block>

      <demo-block title="徽标提示">
        <z-tabbar :fixed="false" v-model="active2">
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search" dot>标签</z-tabbar-item>
          <z-tabbar-item icon="bell" badge="5"> 标签 </z-tabbar-item>
          <z-tabbar-item icon="setting" badge="20"> 标签 </z-tabbar-item>
        </z-tabbar>
      </demo-block>
      
      <demo-block title="自定义图标">
        <z-tabbar :fixed="false" v-model="active3">
          <z-tabbar-item badge="3">
            <text>自定义</text>
            <template #icon="props">
              <image
                class="image"
                :src="props.active ? icon.active : icon.inactive"
              />
            </template>
          </z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="setting">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>

      <demo-block title="自定义颜色">
        <z-tabbar :fixed="false" v-model="active4" active-color="#ee0a24">
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="bell">标签</z-tabbar-item>
          <z-tabbar-item icon="setting">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>

      <demo-block title="监听切换事件">
        <z-tabbar :fixed="false" v-model="active5" @change="onChange">
          <z-tabbar-item icon="home">标签 1</z-tabbar-item>
          <z-tabbar-item icon="search">标签 2</z-tabbar-item>
          <z-tabbar-item icon="bell">标签 3</z-tabbar-item>
          <z-tabbar-item icon="setting">标签 4</z-tabbar-item>
        </z-tabbar>
      </demo-block>

      <demo-block title="背景">
          <view class="mb-20 text-greyDark text-size-n">
            背景样式 - 默认
            </view>
          <z-tabbar :fixed="false" v-model="active6" background >
            <z-tabbar-item icon="home">标签</z-tabbar-item>
            <z-tabbar-item icon="search">标签</z-tabbar-item>
            <z-tabbar-item icon="bell">标签</z-tabbar-item>
            <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
          </z-tabbar>
          
          <view class="my-20 text-greyDark text-size-n">
          背景样式 + 品牌色背景
          </view>
        <z-tabbar :fixed="false" v-model="active_bg_2" background primary-background>
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="bell">标签</z-tabbar-item>
          <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>
      
      <demo-block title="圆角">
        <z-tabbar :fixed="false" v-model="active7" float background  primary-background>
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="bell">标签</z-tabbar-item>
          <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>
      
      <demo-block title="动画">
          <view class="my-20 text-greyDark text-size-n">
            默认样式 - 默认动画
          </view>
          <z-tabbar :fixed="false" v-model="an_1"  >
            <z-tabbar-item icon="home">标签</z-tabbar-item>
            <z-tabbar-item icon="search">标签</z-tabbar-item>
            <z-tabbar-item icon="bell">标签</z-tabbar-item>
            <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
          </z-tabbar>
          
          <view class="my-20 text-greyDark text-size-n">
            默认样式 + 开启 animate=true 动画
            </view>
          <z-tabbar :fixed="false" v-model="an_2"  animate >
            <z-tabbar-item icon="home">标签</z-tabbar-item>
            <z-tabbar-item icon="search">标签</z-tabbar-item>
            <z-tabbar-item icon="bell">标签</z-tabbar-item>
            <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
          </z-tabbar>
          
          <view class="my-20 text-greyDark text-size-n">
            品牌色背景样式 - 默认动画
            </view>
          <z-tabbar :fixed="false" v-model="an_3" background  primary-background>
            <z-tabbar-item icon="home">标签</z-tabbar-item>
            <z-tabbar-item icon="search">标签</z-tabbar-item>
            <z-tabbar-item icon="bell">标签</z-tabbar-item>
            <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
          </z-tabbar>
          
          <view class="my-20 text-greyDark text-size-n">
          品牌色背景样式 + 开启 animate=true 动画
          </view>
        <z-tabbar :fixed="false" v-model="an_4" background animate  primary-background>
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="bell">标签</z-tabbar-item>
          <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>
      
      <demo-block title="圆角悬浮">
        <z-tabbar :fixed="true" placeholder v-model="active8" float background>
          <z-tabbar-item icon="home">标签</z-tabbar-item>
          <z-tabbar-item icon="search">标签</z-tabbar-item>
          <z-tabbar-item icon="bell">标签</z-tabbar-item>
          <z-tabbar-item icon="setting" badge="5">标签</z-tabbar-item>
        </z-tabbar>
      </demo-block>
    </view>
  </DemoPage>
</template>
<script lang="ts" setup>
import { ref } from 'vue'
import { useToast } from '../../uni_modules/zebra-ui'
const toast = useToast()
const active = ref(0)
const active2 = ref(0)
const active3 = ref(0)
const active4 = ref(0)
const active5 = ref(0)
const active6 = ref(0)
const active_bg_2 = ref(0)
const active7 = ref(0)
const an_1 = ref(0)
const an_2 = ref(0)
const an_3 = ref(0)
const an_4 = ref(0)
const active8 = ref(0)
const activeName = ref('home')
const activeTabbar2 = ref(0)
const activeTabbar3 = ref(0)
const nav_active = ref(0)

const icon = {
  active: 'https://cdn.zebraui.com/zebra-ui/images/assets/demo-select.png',
  inactive: 'https://cdn.zebraui.com/zebra-ui/images/assets/demo-noselect.png'
}

const onChange = (index: number) => {
  toast.showToast(`标签 ${index + 1}`)
}

const change_tabbar2 = (index: number)=>{
    console.log('change_tabbar2', index)
}
</script>
<style lang="scss" scoped>
.demo-tabbar {
  .image {
    width: 40rpx;
    height: 40rpx;
  }
}


</style>
