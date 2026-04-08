<template>
    <dialog id="payment_confirmation" class="modal">
            <div 
                :class="[
                    { 'bg-gradient-to-r from-violet-700 to-purple-500': $route.name == 'index' },
                    { 'bg-gradient-to-r from-fuchsia-700 to-pink-500': $route.name == 'fastdraw' }
                ]" 
                class="modal-box space-y-4 text-white">
                <form method="dialog">
                    <button class="btn btn-sm btn-circle btn-ghost absolute right-2 top-2">✕</button>
                </form>
                <h3 class="font-bold text-lg text-center">Your Ticket Info</h3>

                <div class="flex justify-between p-3">
                    <div class="inline-block space-y-1">
                        <div class="text-xs opacity-40">
                            Ticket Number
                        </div>
                        <div class="text-sm font-medium">
                            Ref 20231124-1630
                        </div>
                    </div>
                    <div class="inline-block text-right space-y-1">
                        <div class="text-xs opacity-40">
                            Date
                        </div>
                        <div class="text-sm font-medium">
                            Dec 21, 2023
                        </div>
                    </div>
                </div>

                <div class="text-white rounded-lg border-2 border-dashed border-white/20">
                    <div class="flex justify-between p-4 border-b border-white/10">
                        <div class="inline-block">
                            <div class="text-xs opacity-40">
                                Numbers
                            </div>
                        </div>
                        <div class="inline-block">
                            <div class="text-xs opacity-40">
                                Amount
                            </div>
                        </div>
                    </div>
                    <div class="space-y-4 p-4">
                        <div v-for="(set, setIndex) in sets" :key="setIndex" class="flex justify-between">
                            <div class="inline-block">
                                <div class="text-sm font-medium opacity-80">
                                    {{ set.join(' - ') }}
                                </div>
                            </div>
                            <div class="inline-block">
                                <div class="flex items-center gap-1">
                                    <icon-chizcoin class="w-5" />
                                    <span class="text-sm font-semibold">
                                        10
                                    </span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="flex items-center justify-between text-white rounded-lg p-4 bg-white/10">
                    <div class="inline-block">
                        <div class="text-xs opacity-40">
                            Total Amount
                        </div>
                    </div>
                    <div class="inline-block">
                        <div class="flex items-center gap-1">
                            <icon-chizcoin class="w-5" />
                            <span class="text-sm font-semibold">
                                {{ sets.length + '0' }}
                            </span>
                        </div>
                    </div>
                </div>

                <div class="modal-action">
                    <form method="dialog" class="flex justify-between gap-3 w-full">
                        <button class="btn uppercase !bg-white hover:-translate-y-1 hover:scale-110">
                            Cancel
                        </button>
                        <button class="btn uppercase text-white border-0 bg-gradient-to-t from-green-600 to-lime-500 hover:-translate-y-1 hover:scale-110">
                            Yes, I'm sure
                        </button>
                    </form>
                </div>
            </div>
        </dialog>
</template>

<script>
export default {
  props: {
    sets: Array,
  },
};
</script>