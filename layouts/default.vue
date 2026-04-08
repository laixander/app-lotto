<template>
    <div class="drawer drawer-end h-full">
        <input id="my-drawer" type="checkbox" class="drawer-toggle" />
        <div class="drawer-content">
            <slot name="main"></slot>
        </div>
        <div class="drawer-side overflow-x-hidden">
            <label for="my-drawer" aria-label="close sidebar" class="drawer-overlay"></label>
            <div :class="[{ 'bg-violet-900/80': $route.name == 'index' },{ 'bg-pink-900/80': $route.name == 'fastdraw' }]" class="menu p-0 w-80 min-h-full backdrop-blur-lg">
                <!-- Sidebar content here -->
                <div :class="[{ 'text-purple-500': $route.name == 'index' },{ 'text-pink-500': $route.name == 'fastdraw' }]" class="text-sm font-bold uppercase flex justify-between items-center w-full p-4 border-b border-white/10">
                    Your Tickets <icon-ticket />
                </div>
                <div class="p-4 space-y-2">
                    <slot name="drawer"></slot>
                </div>
            </div>
        </div>
    </div>
</template>