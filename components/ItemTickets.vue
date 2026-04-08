<template>
    <a onclick="my_ticket.showModal()" role="button" class="group block overflow-hidden rounded bg-gradient-to-b from-white/10 transition transform ease-in-out duration-500 hover:bg-white/10 hover:-translate-y-0.5">
        <div class="h-[3px] bg-gradient-to-r from-indigo-500 via-purple-500 to-pink-500 transform ease-in-out scale-x-0 origin-center duration-500 group-hover:scale-x-100"></div>
        <div class="pt-2 px-3 pb-3 space-y-1">
            <div class="text-white text-sm font-bold">
                <!-- <slot name="refnum"></slot> -->
                {{ refnum }}
            </div>
            <div class="text-white text-xs opacity-30">
                <!-- <slot name="date"></slot> -->
                {{ date }}
            </div>
        </div>
    </a>
</template>

<script setup>
    const props = defineProps({
        refnum: String,
        date: String
    })
</script>