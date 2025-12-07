<template>
    <div :class="{back:colourFull}">
        <p>{{ data.name }}</p>
        <p>{{ data.email }}</p>
        <button v-on:click="Getreuse(data.name)">Alert Name</button>
    </div>
    <!-- <p>{{ text }}</p> -->
    <h2 :class="applyStyles">Apply Style</h2>
    <button v-on:click="colourFull=!colourFull">Apply</button><br>
    <input type="text" placeholder="Ref Input" ref="input" >
    <button v-on:click="refGet">Call Ref</button>
    <br><br>
    <form>
        <label for="">Email :</label>
        <input type="email" placeholder="email" required v-model="form.email" >
        <label for="">Password :</label>
        <input type="password" placeholder="password" required v-model="form.password" >
        <button v-on:click="login()" type="button">Login</button>
    </form>
    <p>Email:{{form.email}}</p>
    <p>Password:{{form.password}}</p>
    <br>
    <input type="text" v-model.lazy.trim="letter">
    <p>Prompt:{{letter}}</p>
    <h1>{{ count }}</h1>
    <button v-on:click="count=count+1">+</button>
    <button v-on:click="count=count-1">-</button>
</template>

<script>
    export default {
        name:'UserComp',
        data(){
            return {
                text:"Ahsan Ali",
                colourFull:false,
                form:{
                    email:"",
                    password:""
                },
                letter:"",
                count:0
            }
        },
        methods:{
            refGet(){
                this.$refs.input.focus();
                this.$refs.input.style.color="red"
                let val = this.$refs.input.value;
                console.log(val);
            },
            login(){
                console.log("Values",this.form);
            }
        },
        props:{
            data:Object,
            Getreuse:Function
        },
        computed:{
            applyStyles(){
                return {
                    green:this.colourFull,  // prpoerty always use in this way 
                    err:true,
                    other:true
                }
            }
        },
        watch:{
            count(){
                alert("value Change")
            }
        }
    }
</script>

<style scoped>
    .back{
        background-color: black;
        color: white;
    }
    .err{
        color: red;
        font-size: 20px;
    }
    .other{
        background-color: yellow;
    }
</style>