创建一个子组件Child

```js
<template>
    <span>{{ message }}</span>
</template>

<script>
    export default {
        name: 'child',
        props: {
            message: String
        }
    }
</script>
```

在父组件中使用


```js
<template>
    <div class="hello">
        <Child message="Hello child!" />
    </div>

</template>

<script>
    import Child from './Child'

    const data = {

    }
    export default {
        name: 'hello',
        components: { Child },
        data () {
            return data
        }
    }
</script>
```