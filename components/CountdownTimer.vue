<template>
    <div class="lg:col-span-2">
        <div class="grid grid-flow-col gap-4 text-center">
            <!-- <div class="flex justify-center items-center w-auto p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg uppercase text-xs text-white">
                <span class="[writing-mode:vertical-lr] whitespace-nowrap">Next Draw</span>
            </div> -->
            <countdown-item :value="days" unit="days" />
            <countdown-item :value="hours" unit="hours" />
            <countdown-item :value="minutes" unit="min" />
            <countdown-item :value="seconds" unit="sec" />
        </div>
    </div>
</template>
  
<script setup>
import CountdownItem from './CountdownItem.vue';
import { ref, onMounted, onUpdated, defineProps } from 'vue';

const { targetDateProp } = defineProps(['targetDateProp']);

const targetDate = ref(new Date(targetDateProp).getTime());
const days = ref(0);
const hours = ref(0);
const minutes = ref(0);
const seconds = ref(0);

const updateCountdown = () => {
    const currentDate = new Date().getTime();
    const timeDifference = targetDate.value - currentDate;

    days.value = Math.floor(timeDifference / (1000 * 60 * 60 * 24));
    hours.value = Math.floor((timeDifference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
    minutes.value = Math.floor((timeDifference % (1000 * 60 * 60)) / (1000 * 60));
    seconds.value = Math.floor((timeDifference % (1000 * 60)) / 1000);

    // Add leading zeros for single-digit values
    days.value = days.value.toString().padStart(2, '0');
    hours.value = hours.value.toString().padStart(2, '0');
    minutes.value = minutes.value.toString().padStart(2, '0');
    seconds.value = seconds.value.toString().padStart(2, '0');
};

onMounted(() => {
    updateCountdown();
    setInterval(updateCountdown, 1000);
});

onUpdated(() => {
    // Update targetDate if it changes in the parent component
    targetDate.value = new Date(targetDateProp).getTime();
});
</script>
  
<style scoped>
/* Add any necessary styles */
</style>
  