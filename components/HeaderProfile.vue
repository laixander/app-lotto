<template>
    <div class="flex flex-col justify-between h-full">
        <div class="flex justify-between items-center">
            <div class="space-y-1">
                <div class="flex items-center gap-1">
                    <icon-chizcoin class="w-5" />
                    <span class="text-sm text-yellow-500 font-bold">
                        {{ balance }}
                    </span>
                </div>
                <div class="text-white text-sm">
                    {{ username }}
                </div>
            </div>
            <div class="avatar">
                <div class="w-16 rounded-full">
                    <img :src="getImageUrl()">
                </div>
            </div>
        </div>

        <div class="flex gap-2">
            <button class="btn btn-ghost btn-block shrink border-0 text-white text-sm font-bold uppercase p-3 rounded bg-gradient-to-b from-white/10 hover:bg-white/20">Login</button>
            <button class="btn btn-ghost btn-block shrink border-0 text-white text-sm font-bold uppercase p-3 rounded bg-gradient-to-b from-white/10 hover:bg-white/20">Sign Up</button>
        </div>
    </div>
</template>

<script>
export default {
    props: {
        imgFilename: String,
        balance: String,
        username: String,
    },
    methods: {
        getImageUrl() {
            return new URL(`../assets/img/${this.imgFilename}`, import.meta.url)
        }
    }
}
</script>