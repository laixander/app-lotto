<template>
    <div class="p-4 space-y-4 rounded backdrop-blur bg-gradient-to-b from-black/50 to-black/30">
        <!-- <div :class="[{ 'text-purple-600': $route.name == 'index' },{ 'text-pink-600': $route.name == 'fastdraw' }]" class="text-sm font-bold uppercase flex justify-between items-center w-full"> -->
        <div class="text-purple-600 text-sm font-bold uppercase flex justify-between items-center w-full">
            {{ header }}
            <slot></slot>
        </div>
        <div class="space-y-2">
            <slot name="content"></slot>
        </div>

        <label for="my-drawer" role="button" class="text-xs text-yellow-500 text-center block drawer-button">{{ more }}</label>
            
        <!-- <a class="text-xs text-yellow-500 text-center block">
            {{ more }}
        </a> -->
    </div>
</template>

<script setup>
    const props = defineProps({
        header: String,
        more: String
    })
</script>