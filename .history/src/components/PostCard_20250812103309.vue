<template>
    <div v-if="price>100" :style="{greatColor}"
        <li>{{ formatPrice }}</li>
    </div>
    <li>{{ formattedTitle}}</li>
</template>
<script setup>
import { formatTitle } from '@/utils';
import { computed } from 'vue';
const props = defineProps({
    title:{
        type: String,
        required: true,
    },
    price:{
        type: Number,
        requied: true, 
        methods: {
            formatPrice(price){
                return price.toFixed(2);
            }
        }
    },
    // computed:{
    //     formatPrice(){
    //         return this.price.toFixed(2);
    //     }
    // }, 
    inStock:{
        type: Boolean,
        required: true,
    },
    category: {
        type: String,
        required: true,
    }
})

const formattedTitle=computed(()=> formatTitle(props.title.price.category))
</script>

<style scoped>

</style>