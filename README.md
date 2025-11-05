# vue-demo

## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

---

## vue2 → vue3 변경 요약 (리팩터링 정리)

| 구분 | Vue2 방식 | Vue3 변경 방식 | 비고 |
|-----|-----------|---------------|------|
| 상태(state) 선언 | `data() { return { ... } }` | `ref()`, `reactive()` | `this` 사용 제거 |
| 계산된 값 | `computed: { ... }` | `computed()` | 함수 형태로 관리 |
| 메서드 | `methods: { ... }` | `setup()` 내부 함수 | `return` 을 통해 템플릿에 노출 |
| 감시자 | `watch: { ... }` | `watch()` | 감시 대상 및 콜백 명확화 |
| props | `props: { ... }` | `setup(props)` 또는 `defineProps()` (`<script setup>`) | `props.message` 형태로 접근 |
| 이벤트 emit | `this.$emit('event')` | `emit()` 또는 `defineEmits()` | `setup(props, { emit })` 형태 |
| Provide / Inject | `provide() {}` / `inject: []` | `provide()` / `inject()` | `<script setup>` 에서 직접 호출 |
| 라이프사이클 훅 | `mounted`, `updated` 등 Options API | `onMounted`, `onUpdated` 등 Composition API | 훅 이름 변경 |

---

## 동작 확인용 스크린샷


![img.png](img/ex1-E01.png) | E01-instance.vue


![img.png](img/ex1-E02.png) | E02-reactive.vue


![img.png](img/ex1-E03.png) | E03-binding.vue


![img.png](img/ex2-E04.png) | E04-directives.vue


![img.png](img/ex3-E05.png) | E05-ParentComponent.vue


![img.png](img/ex4-E06.png) | E06-ParentComponent.vue


![img.png](img/ex5-E07.png) | E07-OptionsAPI.vue


![img.png](img/ex5-E08.png) | E08-composition.vue


![img.png](img/ex5-E09.png) | E09-composition.vue


![img.png](img/ex6-E10.png) | E10-ref.vue


![img.png](img/ex6-E11.png) | E11-reactive.vue


![img.png](img/ex6-E12.png) | E12-refcomponent.vue




