# 属性 / property

## Animal.list : String[]  
* get all the animals name from the store( defalut only chameleon )  
  从获取仓库中获取所有动物的名字（默认的仓库只有变色龙）  
```js
console.log(Animal.list)
```

## Animal.conf : Configure 
* alias Animal.prototype.conf  
  同 Animal.prototype.conf  

  | animal property | type | desc | 描述 |  
  | -------- | ---- | ---- | --- |
  | Configure.animal.name | 'chameleon' \| 'random' | the animal name | 动物名字 |
  | Configure.animal.animation | 'fade' \| 'slide' \| 'scroll' \| 'none' | the animal animation | 动物出现和消失的动画 |

  | msg property | type | desc | 描述 |  
  | -------- | ---- | ---- | --- |
  | Configure.msg.mount | String \| Element | where to mount (support CSS selector) | 挂载元素（支持CSS选择器）
  | Configure.msg.duration | 'auto' \| Number \| {base:Number,increase:Number} | the duration, if 'auto', it will set the time from the length of the word, you can set with {base:Number,increase:Number} also  | 消息持续的时间，如果设置为'auto'，将会根据word的长度来自动显示时长，你也可以使用 {base:Number,increase:Number}来自定义第个字的时长
  | Configure.msg.animation | 'fade' \| 'slide' \| 'scroll' \| 'none' | the message animation | 消息出现和消失的动画 |
  | Configure.msg.BG_primary | String | the background color of say mode | say 消息的背景
  | Configure.msg.COLOR_primary | String | the text color for say mode | say 消息的字体颜色

  | dialog property | type | desc | 描述 |  
  | -------- | ---- | ---- | --- |
  | Configure.dialog.autoClose | Boolean | auto close when click the button | 在点击按钮后自动关闭 |
  | Configure.dialog.required | Boolean | require the input when click the √ button | 点击√按钮时需要输入回答
  | Configure.dialog.placeholder | String | the placeholder of aks's input | ask方法下input的placeholder |
  | Configure.dialog.BG_mask | String | the background of mask | 遮罩层的背景 |
  | Configure.dialog.BG_dialog | String | the background of dialog | 对话框的背景 |
  | Configure.dialog.BG_confirm | String | the background of √ button | √按钮的背景 |
  | Configure.dialog.BG_cancel | String | the background of x button | x按钮的背景 |
  | Configure.dialog.COLOR_dialog | String | the text color of dialog | 对话框的字体色 |
  | Configure.dialog.COLOR_confirm | String | the text color of √ button | √按钮的文字色 |
  | Configure.dialog.COLOR_cancel | String | the text color of x button | x按钮的文字色 |
  | Configure.dialog.TEXT_confirm | String | the text of √ button | √按钮的文字 |
  | Configure.dialog.TEXT_cancel | String | the text of x button | x按钮的文字 |

  | loading property | type | desc | 描述 |  
  | -------- | ---- | ---- | --- |
  | Configure.loading.direction | 'row' \| 'column' | the direction of animal and text | 动物和文字的方向
  | Configure.loading.BG_mask | String | the background of mask | 遮罩层的背景 |
  | Configure.loading.COLOR_text | String | the text color of loading | loading 文字颜色 |

  | progress property | type | desc | 描述 |  
  | -------- | ---- | ---- | --- |
  | Configure.progress.keep | Number | the time(ms) to hide when the progress achieve 100% | 当进度达到100%后消息的时间 | 
  | Configure.progress.position | 'top' \| 'bottom' | the position of the progress | 进度条出现的位置 |
  | Configure.progress.BG_mask | String | the background of mask |遮罩层的背景 |
  | Configure.progress.BG_progress | String | the background of progress | 进度条背景 |
  | Configure.progress.COLOR_text | String | the text color of progress | 进度条百分比文字颜色 |
```js
// 修改 say 的背景色
Animal.conf.msg.BG_primary = '#6aab20'
// or 
const animal = new Animal ({
  msg : {
    BG_primary: '#6aab20'
  }
})
console.log(animal.conf)
```

# Method 

## Animal.add(name:String, source:String) :void  
* add the animal to the store  
  添加动物进仓库
```js
Animal.add('hamster', 'https://avatars2.githubusercontent.com/u/25004510?s=40&v=4')
console.log(Animal.list)
```

## Aniaml.remove(name: String) : void  
* remove the animal from the store  
  从仓库中移除某只动物1 
``` js
Animal.remove('hamster', 'https://avatars2.githubusercontent.com/u/25004510?s=40&v=4')
console.log(Animal.list)
```

## Animal.clear() : void
* clear the animal store  
  清除仓库中的所有动物 
```js
Animal.clear()
console.log(Animal.list)
```

## Animal.say(word: String) : void
* alias Animal.prototype.say
* call a message  
  弹出一则消息
``` js
Animal.say('hello word.')
// or 
const animal = new Animal({
  //... conf
})
animal.say('hello word.')
```

## Animal.tell(something: String) : Promise<{close:Function}>
* alias Animal.prototype.tell
* call a dialog with a confirm button
  弹出一个带确认按钮的对话框
``` js
Animal.tell('I tell you.')
  .then(({close}) => {
    // if Configure.dialog.auto === false
    // close()
    console.log('you click')
  })
// or
animal.tell('I tell you.')
```

## Animal.confirm(question: String) : Promise<{close:Function}>
* alias Animal.prototype.confirm
* call a dialog with a confirm button and a cancel button
  弹出一个带确认和取消按钮的对话框
``` js
Animal.confirm('?????.')
  .then(() => console.log('you choose yes'))
  .catch(() => console.log('you choose no'))
// or
animal.confirm('I tell you.')
  .then(() => console.log('you choose yes'))
  .catch(() => console.log('you choose no'))
```

## Animal.ask(question: String) : Promise<{close:Function, answer:String}>
* alias Animal.prototype.ask
* call a dialog with a input and buttons
  弹出一个带输入框的对话框
``` js
Animal.ask(question)
  .then(({answer}) => console.log('you answer is ' + answer))
  .catch(({answer}) => console.log('you reject to answer.'))
```

## Animal.loading(tipText: String) : void
* alias Animal.prototype.loading
* call a loading
  弹出一个加载动画
``` js
Animal.loading('loading...')
```

## Animal.progress(percentage: Numver) : void
* alias Animal.prototype.progress
* call a progress
  弹出一个加载进度条动画
``` js
Animal.progress(0)
setTimeout(() => Animal.progress(100), 1000)
```

## Animal.quiet(type: 'loading'|'progress') : void
* alias Animal.prototype.quiet
* close the loading or the progress
  关闭加载动画
``` js
Animal.quiet('loading')
Animal.quiet('progress')
```
