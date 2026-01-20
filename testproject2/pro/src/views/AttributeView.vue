<template>
<div>
    <input type="text" name="" id="" v-bind:value="userId"/>
    <button @click="checkId()">ID_CHECK</button>
    <input type="text" name="" id="" value="KimSoondong"/>
    <br />
    <br />
    <input type="search" v-model="text1" />
    <button :disabled="text1 === ''">조회</button>
    <p :style="style0">{{title}}</p>
    <img :src="imgSrc" alt="" style="width:500px; height: auto" />

</div>
</template>

<script>

export default{ 
    name:'',
    components:{},
    data(){
        return{
            userId:'pieterKim',
            imgSrc:"dog-4988985_640.jpg",
            title: "강아지 이쁘네",
            style0: {
                color : "blue",
                fontSize : "30px"
            },
            text1: ""

        };
    },
    setup(){},
    created(){},
    mounted(){},
    unmounted(){},
    methods:{
        checkId(){
            console.log(this.userId)
        }
    }
}
</script>