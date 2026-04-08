<template>
    <div class="flex items-center gap-4">
        <div class="text-white text-2xl font-semibold inline-flex justify-center items-center w-16 h-16 rounded-xl bg-gradient-to-b from-green-500 to-emerald-700">
            {{ number }}
        </div>
        <div class="space-y-0.5">
            <div class="text-white font-bold">
                {{ def }}
            </div>
            <div class="text-sm text-white opacity-20">
                {{ subdef }}
            </div>
        </div>
    </div>
</template>

<script setup>
    const props = defineProps({
        number: String,
        def: String,
        subdef: String
    })
</script>