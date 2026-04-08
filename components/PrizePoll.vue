<template>
    <div class="flex flex-col items-center border-4 border-orange-500 px-2 rounded-xl lg:col-span-2">
        <div class="flex items-center justify-center gap-4 h-full">
            <icon-chizcoin class="w-14" />
            <span class="text-5xl font-semibold text-transparent bg-clip-text bg-gradient-to-t from-gray-200 to-white">
                {{ prize }}
            </span>
        </div>

        <div class="text-white flex justify-between items-center w-full">
            <div class="w-full text-sm text-center">
                <span class="text-white/50">Draw Date: </span>{{ date }}
            </div>
            <div class="w-full bg-orange-500 px-2 py-1 rounded-lg rounded-b-none inline-block text-sm text-white text-center uppercase font-bold self-bottom antialiased">
                {{ title }}
            </div>
            <div class="w-full text-sm text-center">
                <span class="text-white/50">Your Entry: </span>{{ entry }}
            </div>
        </div>
    </div>
</template>

<script setup>
    const props = defineProps({
        prize: String,
        date: String,
        title: String,
        entry: String
    })
</script>