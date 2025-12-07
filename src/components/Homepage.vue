<template>
    <h1>Home Page</h1>
    <p>Ahsan {{"Ahsan".length}}</p>
    <p>Email : {{email}}</p>
    <p>Mobile : {{mobile}}</p>
    <!-- <p>Mobile : {{mobile==8888}}</p> -->
    <p>Name : {{getName("Hasnain")}}</p>
    <p>Name : {{getName("Ahsan")}}</p>
    <p>Data : {{getdata().email}}</p>
    <h2>{{count}}</h2>
    <button v-on:click="test('Button Clicked')">Click me!</button>
    <button v-on:dblclick="test('Button 2 Double Clicked')">Click me!</button><br><br>
    <input type="text" placeholder="enter number" v-model="count">
    <br><br>
    <input type="email" placeholder="enter Email" v-model="emailA" >
    <br><br>
    <input type="password" placeholder="enter Password" v-model="password" >
    <button @click="getValue">Get Values</button>
    <p v-if="show">If Condition</p>
    <!-- <p v-else>Else Condition</p> -->
    <br>  
    <!-- <button v-on:click="show=false">Condition</button> -->
    <button v-on:click="show=!show">Condition</button>
    <ul>
      <li v-for="item in technology" :key="item">{{item}}</li>
    </ul>
    <ul>
      <li v-for="item in user" :key="item.name">
      Name : {{ item.name }} and Email is : {{ item.email }}
      </li>
    </ul>
    <Childcomp name="Ahsan Ali" :user="userA" :getFun="getFun" />
    <ul>
      <li v-for="item in user" :key="item.name">
        <Usercomp :data="item" :Getreuse="Getreuse" />
      </li>
    </ul>
</template>

<script> 

import Childcomp from './Childcomp.vue';
import Usercomp from './Usercomp.vue';
export default {
  name: "HomePage",
  components:{
    Childcomp,
    Usercomp
  },
  data(){ 
    return {
      email:"ahsanalise226@gmail.com",
      mobile:923181017031,
      count:0,
      password:null,
      emailA:null,
      show:true,
      technology:["python","java","Dart","Flutter"],
      user:[
        {name:"Ahsan",email:'ahsanalise226@gmail.com'},
        {name:"Arham",email:'arham@gmail.com'},
        {name:"Hasnain",email:'hasnain@gmail.com'},
      ],
      userA:{name:"Ahsan",email:'ahsanalise226@gmail.com'},
      getFun(){
        console.log("Function Passed");
      },
    }
  },
  methods:{
    getName(name){
        return name
    },
    Getreuse(name){
        alert(name);
    },
    getdata(){
      return {
        name:"Mujtaba Baig",
        // email:"mojo@gmail.com"
        email:this.email
      }
    },
    test(){
      // alert(data)
      this.count = this.count + 1; 
    },
    getValue(){
      console.log(this.email,this.password);
    }
  }
}
</script>

<!-- scoped  means jis component sirf isee component par css apply hogee -->
<style scoped>
  h1{
    color: blue;
  }
</style>

<!-- Model wo hota hay jhann hum apnna javascript ka code likhtay hein -->
<!-- 1 Property ko dono trf say bind krdena model and view dono side say bind krdena two way binding khelati hay -->
<!-- ku kay jb bhi ap model mai chnage kro tw immediately uska repsonce apko view mai dekhay  or jb view mai kro tw model mai-->