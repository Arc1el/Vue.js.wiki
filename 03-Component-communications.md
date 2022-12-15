# 컴포넌트 통신 방식

- 뷰 컴포넌트는 각각의 고유한 데이터 유효 범위를 가짐
- 컴포넌트간 데이터를 주고받기 위해서는 특정한 "규칙"을 따라야 함
- 규칙(rules)
  - 상위 -> 하위 : 프롭스 (props)
  - 하위 -> 상위 : 이벤트 (event)
    <a href="https://dzone.com/articles/how-do-components-interact-in-vue-and-what-is-vuex"><img src="https://user-images.githubusercontent.com/8403172/207836580-240c6bd3-328e-4afe-9759-e0d1cc03eb4c.png"></a>
- 컴포넌트 통신방식이 필요한 이유
  - 특정 컴포넌트의 변화에 따라 다른 컴포넌트가 유기적으로 데이터를
    주고받았을때 데이터의 흐름을 예측하기 어려움 (MVC 패턴)
  - 프롭스, 이벤트만 사용하므로 데이터의 흐름을 추적하기가 용이해짐 (버그, 디버깅의 유리함. 유지보수의 편리함)

# Props (상위 -> 하위)
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body>
    <div id="app">
      <app-header v-bind:propsdata="message"></app-header>
      <app-content v-bind:propsdata="num"></app-content>
      <app-footer v-bind:propsdata="res"></app-footer>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
    <script>
      var app_header = {
        template: "<h1>{{ propsdata }}</h1>",
        //root data to props
        props: ['propsdata']
      }

      var app_content = {
        template: "<h1>{{ propsdata }}</h1>",
        //root data to props
        props: ['propsdata']
      }

      var app_footer = {
        template: "<h1>{{ propsdata }}</h1>",
        //root data to props
        props: ['propsdata']
      }

      new Vue({
        el: '#app',
        components: {
          'app-header' : app_header,
          'app-content' : app_content,
          'app-footer' : app_footer
        },
        data: {
          //root data
          message : 'hi',
          num : 10,
          res : "ok"
        }
      })
    </script>
  </body>
</html>
```
# Event Emit (하위 -> 상위)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <div id="app">
    <p>{{ num }}</p>
    <!-- <app-header v-on:하위컴포넌트에서 발생한 이름="상위컴포넌트의 메서드 이름"></app-header> -->
    <app-header v-on:pass="logText">
    </app-header>
    <app-content v-on:add="increaseNum"></app-content>
  </div>
  <script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
  <script>
    var app_header = {
      template: '<button v-on:click="passEvent">click me</buttion>',
      methods : {
        passEvent : function() {
          this.$emit('pass');
        }
      }
    }
    var app_content = {
      template: '<button v-on:click="addEvent">add</buttion>',
      methods : {
        addEvent : function() {
          this.$emit("add")
        }
      }
    }

    new Vue({
      el: '#app',
      components: {
        'app-header' : app_header,
        'app-content' : app_content
      },
      methods : {
        logText: function() {
          console.log('hi');
        },
        increateNum: function() {
          this.num ++;
          console.log(this.num)
        }
      },
      data : {
        num : 10
      }
    })
  </script>
</body>
</html>
```