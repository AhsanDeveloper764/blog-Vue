<template>
    <h1>Child Component</h1>
    <p>{{ user.name }}</p>
    <button v-on:click="getFun()">Data Passed Parent to Child Component</button>
</template>

<script>
    export default {
        name:"ChildComp",
        props:{
            name:String,
            user:Object,
            getFun:Function
        }
    }
</script>