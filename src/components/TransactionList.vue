<template>
  <h3>History</h3>
  <ul id="list" class="list">
    <li v-for="transaction in transactions" :key="transaction.id" :class="transaction.amount < 0 ? 'minus' : 'plus'">
      {{ transaction.text }} <span>${{ transaction.amount }}</span><button @click="deleteTransaction(transaction.id)" class="delete-btn">x</button>
    </li>
  </ul>
  <!--<ul id="list" class="list">
     <li class="minus">
      Cash <span>-$400</span><button class="delete-btn">x</button>
    </li>
    <li class="plus">
      Paycheck <span>$300</span><button class="delete-btn">x</button>
    </li>
  </ul>-->
</template>
<script setup>
/*
export default{
   vuejs2 data(){
    return {
      transactions: [
        {id: 1 , text: 'Flower',amount : -19.99},
        {id: 2 , text: 'Salary',amount : 299.99},
        {id: 3 , text: 'Books',amount : -12},
        {id: 4 , text: 'Camera',amount : 150},
      ]
    }
  }
  vuejs3 downbelow
  setup(){
    const transactions = [
      {id: 1 , text: 'Flower',amount : -19.99},
      {id: 2 , text: 'Salary',amount : 299.99},
      {id: 3 , text: 'Books',amount : -12},
      {id: 4 , text: 'Camera',amount : 150},
    ];
    return {
      transactions
    }
  }
}*/
import {defineProps,defineEmits} from 'vue';

const emit = defineEmits(['transactionDeleted'])
defineProps({
  transactions:{
    type:Array,
    required:true
  }
})

const deleteTransaction = (id)=>{
  emit('transactionDeleted' ,id)
}
</script>