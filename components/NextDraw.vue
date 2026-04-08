<template>
    <div class="lg:col-span-2">
        <div class="grid grid-flow-col gap-4 text-center">
            <div class="flex justify-center items-center w-auto p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg uppercase text-xs text-white">
                <span class="[writing-mode:vertical-lr] whitespace-nowrap">Next Draw</span>
            </div>
            <div class="flex flex-col items-center p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg text-sm font-light text-yellow-500">
                <span class="font-mono text-5xl text-white">
                    <span>
                        {{ days }}
                    </span>
                </span>
                days
            </div>
            <div class="flex flex-col items-center p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg text-sm font-light text-yellow-500">
                <span class="font-mono text-5xl text-white">
                    <span>
                        {{ hours }}
                    </span>
                </span>
                hours
            </div>
            <div class="flex flex-col items-center p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg text-sm font-light text-yellow-500">
                <span class="font-mono text-5xl text-white">
                    <span>
                        {{ minutes }}
                    </span>
                </span>
                min
            </div>
            <div class="flex flex-col items-center p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg text-sm font-light text-yellow-500">
                <span class="font-mono text-5xl text-white">
                    <span>
                        {{ seconds }}
                    </span>
                </span>
                sec
            </div>
        </div>
    </div>
</template>

<script>
    import { ref, onMounted } from 'vue';

    const targetDate = new Date("December 31, 2023 23:59:59").getTime();
    const days = ref(0);
    const hours = ref(0);
    const minutes = ref(0);
    const seconds = ref(0);

    const updateCountdown = () => {
        const currentDate = new Date().getTime();
        const timeDifference = targetDate - currentDate;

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
</script>