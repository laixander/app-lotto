<!-- <template>
    <a role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 flex items-center gap-2">
            <slot></slot>
            <div class="text-white text-sm font-bold">
                {{ title }}
            </div>
        </div>
    </a>
</template>

<script setup>
    import { defineProps } from 'vue'
    
    const props = defineProps({
        title: String
    })
</script> -->

<template>
    <NuxtLink to="/" role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 flex items-center gap-2">
            <icon-superlotto />
            <div class="text-white text-sm font-bold">
                Lotto
            </div>
        </div>
    </NuxtLink>
    <NuxtLink to="/megalotto" role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 flex items-center gap-2">
            <icon-fastdraw />
            <div class="text-white text-sm font-bold">
                Mega Lotto
            </div>
        </div>
    </NuxtLink>
    <NuxtLink to="/superlotto" role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 flex items-center gap-2">
            <icon-fastdraw />
            <div class="text-white text-sm font-bold">
                Super Lotto
            </div>
        </div>
    </NuxtLink>
    <NuxtLink to="/ultralotto" role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 flex items-center gap-2">
            <icon-fastdraw />
            <div class="text-white text-sm font-bold">
                Ultra Lotto
            </div>
        </div>
    </NuxtLink>
</template>