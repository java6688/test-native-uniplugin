<template>
  <view class="content">
    <button type="primary" @click="testAsyncFunc2">我的testAsyncFunc</button>
    <button type="primary" @click="testSyncFunc2">我的testSyncFunc</button>
    
    <view style="padding: 50rpx;">
      当前值：{{ count }}
    </view>
    <button type="primary" @click="add">原生插件计算+1，并返回新值</button>
    <button type="primary" @click="sub">原生插件计算-1，并返回新值</button>
    
    <view class="">
      调用python脚本
    </view>
    <view style="padding: 50rpx;">
      当前值：{{ count }}
    </view>
    <button type="primary" @click="pyAdd">py，(value*2)+1</button>
    <view class="">
      定时器：{{ num }}
    </view>
    <button type="primary" @click="startReord">开始录音</button>
    <button type="primary" @click="endReord">结束录音</button>
  </view>
</template>

<script>
  // #ifdef APP-PLUS
  var MyUniPlugin = uni.requireNativePlugin("MyUniPlugin")
  var PyUniPlugin = uni.requireNativePlugin("PyUniPlugin")
  // #endif
  export default {
    data() {
      return {
        count: 0,
        num: 1
      }
    },
    onLoad() {

    },
    methods: {
      testAsyncFunc2() {
        // 调用异步方法
        MyUniPlugin.testAsyncFunc({
            'name': 'vilan',
            'age': 27
          },
          (ret) => {
            console.log("testAsyncFunc2", ret)
            uni.showModal({
              title: "提示",
              content: JSON.stringify(ret)
            })
          })
      },
      testSyncFunc2() {
        // 调用同步方法
        var ret = MyUniPlugin.testSyncFunc({
          'name': 'vilan2',
          'age': 27
        })
        console.log("testSyncFunc2", ret)
        uni.showModal({
          title: "提示",
          content: JSON.stringify(ret)
        })
      },
      add() {
        MyUniPlugin.add({
        		'value': this.count
        	},
        	(ret) => {
            console.log(ret)
            console.log(ret.value)
        		this.count = ret.value
        	})
      },
      sub() {
        MyUniPlugin.sub({
        		'value': this.count
        	},
        	(ret) => {
            console.log(ret)
            console.log(ret.value)
        		this.count = ret.value
        	})
      },
      pyAdd() {
        PyUniPlugin.add({
        		'value': this.count
        	},
        	(ret) => {
            console.log(ret)
            console.log(ret.value)
        		this.count = ret.value
        	})
      },
      startReord() {
        PyUniPlugin.startRecord({
          value: this.num
        }, this.onAudioCallback)
      },
      endReord() {
        PyUniPlugin.stopRecord(null, (data) => {
          console.log("定时器已停止！！！")
          this.num = data.value
        })
      },
      onAudioCallback(data) {
        console.log("监听到数据改变", data.value)
        this.num = data.value
      }
    }
  }
</script>

<style>
  .content {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  .logo {
    height: 200rpx;
    width: 200rpx;
    margin-top: 200rpx;
    margin-left: auto;
    margin-right: auto;
    margin-bottom: 50rpx;
  }

  .text-area {
    display: flex;
    justify-content: center;
  }

  .title {
    font-size: 36rpx;
    color: #8f8f94;
  }
</style>