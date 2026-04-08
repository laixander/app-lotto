<template>
    <div class="space-y-6 p-4 rounded bg-gradient-to-b from-violet-400/[0.08]">
        <div class="text-center text-white space-y-1">
            <h2 class="text-2xl text-yellow-500 font-bold">Your winning ticket!</h2>
            <h5 class="text-sm opacity-50">Max of 5 entries per ticket</h5>
        </div>
        <div class="space-y-5">
            <!-- <div 
                v-for="(set, setIndex) in sets" :key="setIndex" 
                :class="[{ 'border-purple-900': $route.name == 'index' },{ 'border-pink-900': $route.name == 'fastdraw' }]"
                class="flex items-center justify-between py-2 pl-6 pr-2 border border-2 border-dashed rounded-lg"> -->
            <div 
                v-for="(set, setIndex) in sets" :key="setIndex" 
                class="border-purple-900 flex items-center justify-between py-2 pl-6 pr-2 border border-2 border-dashed rounded-lg">
                <span class="text-white text-2xl font-bold antialiased">{{ set.join(' - ') }}</span>
                <div class="space-x-1">
                    <button @click="deleteSet(setIndex)"
                        class="btn btn-square bg-transparent border-0 hover:bg-violet-400/[0.08]">
                        <IconDelete />
                    </button>
                </div>
            </div>
            <!-- <div 
                v-show="sets.length < 5" 
                :class="[{ 'border-purple-900': $route.name == 'index' },{ 'border-pink-900': $route.name == 'fastdraw' }]" 
                class="h-full flex items-center justify-center p-[1.12rem] border border-2 border-dashed  rounded-lg text-white text-lg font-semibold antialiased"> -->
            <div 
                v-show="sets.length < 5" 
                class="border-purple-900 h-full flex items-center justify-center p-[1.12rem] border border-2 border-dashed  rounded-lg text-white text-lg font-semibold antialiased">
                <span v-show="sets.length < 1" class="opacity-20">
                    Pick your winning numbers
                </span>
                <span v-show="sets.length >= 1" class="opacity-20">
                    You can add more entries
                </span>
            </div>
        </div>
        <div class="text-center">
            <button v-if="sets.length >= 1" onclick="payment_confirmation.showModal()"
                class="btn btn-lg uppercase text-white border-0 bg-gradient-to-t from-orange-600 to-amber-500 hover:-translate-y-1 hover:scale-110 shadow-lg shadow-orange-400/20">
                Buy Ticket @ {{ sets.length + '0' }}
            </button>
        </div>
        
        <ticket-dialog :sets="sets" />
    </div>
</template>
  
<script>
import TicketDialog from './TicketDialog.vue';
export default {
    props: {
        sets: Array, // Pass sets as a prop
    },
    components: {
        TicketDialog,
    },
    methods: {
        deleteSet(setIndex) {
            this.$emit('delete-set', setIndex); // Emit custom event to parent
        }
    }
}
</script>