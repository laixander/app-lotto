<template>
    <div class="col-span-3 flex justify-center mt-[-110px] mb-[-60px]">
        <img src="/assets/img/superlotto_logo.png" v-show="$route.name=='index'" />
        <img src="/assets/img/fastdraw_logo.png" v-show="$route.name=='fastdraw'" />
    </div>
</template>

<script>
    import { useRoute } from 'vue-router';
</script>