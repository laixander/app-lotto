<template>
    <div class="gamecard gamecard-superlotto bg-base-300 p-8 rounded h-full flex flex-col justify-between space-y-6">
        <div class="grid grid-cols-6 gap-6">
            <input 
                type="checkbox" 
                :aria-label="n" 
                :value="n" 
                :id="'checkbox-' + n" 
                :disabled="isCheckboxDisabled(n) || sets.length >= 5"
                :checked="isSelected(n)"
                @change="toggleSelection(n)"
                v-model="selectedOptions" 
                v-for="n in 42"
                :key="n"
                class="btn btn-circle text-lg text-slate-900 hover:bg-amber-100 hover:border-amber-400 hover:border-4 hover:-translate-y-1 hover:scale-110 checked:!bg-amber-400 checked:!border-0 checked:!text-slate-900" />
        </div>
        <div class="flex gap-2">
            <button
                @click="clearSelections" 
                :disabled="selectedOptions.length === 0"
                class="btn btn-lg text-white uppercase border-0 btn-block shrink shadow-lg shadow-red-500/20 bg-gradient-to-t from-red-500 to-orange-500 hover:-translate-y-1 hover:scale-110 disabled:opacity-10">
                Clear
            </button>
            <button
                @click="collectAndReturn"
                :disabled="!isCheckboxDisabled(n)"
                class="btn btn-lg text-white uppercase border-0 btn-block shrink shadow-lg shadow-green-700/20 bg-gradient-to-t from-emerald-600 to-green-500 hover:-translate-y-1 hover:scale-110 disabled:opacity-10">
                Enter
            </button>
            <button
                @click="randomSelect"
                :disabled="selectedOptions.length === 6 || selectedOptions.length !== 0 || sets.length >= 5"
                class="btn btn-lg text-amber-900 uppercase border-0 btn-block shrink shadow-lg shadow-yellow-600/20 bg-gradient-to-t from-amber-500 to-yellow-300 hover:-translate-y-1 hover:scale-110 disabled:opacity-10">
                LP
            </button>
        </div>
        <!-- <div class="text-white">Collected Values: {{ collectedValues.join(' - ') }}</div> -->
    </div>

    <ticket :sets="sets" @delete-set="deleteSet" />
</template>
  
<script>
import Ticket from './Ticket.vue';
export default {
    data() {
        return {
            selectedOptions: [],
            collectedValues: [],
            sets: [],
            n: []
        };
    },
    components: {
        Ticket // Register the new component
    },
    methods: {
        collectAndReturn() {
            this.collectedValues = [...this.selectedOptions].slice(0, 6);

            if (this.collectedValues.length > 0 && this.sets.length < 5) {
                this.sets.push(this.collectedValues);
                this.clearSelections();
            }
        },
        randomSelect() {
            // Get a list of available checkbox options
            const availableOptions = Array.from({ length: 42 }, (_, i) => i + 1);

            // Select 6 random checkboxes
            for (let i = 0; i < 6; i++) {
                const randomIndex = Math.floor(Math.random() * availableOptions.length);
                const selectedOption = availableOptions.splice(randomIndex, 1)[0];
                this.selectedOptions.push(selectedOption);
            }
        },
        clearSelections() {
            this.selectedOptions = [];
            this.collectedValues = [];
        },
        deleteSet(setIndex) {
            this.sets.splice(setIndex, 1);
        },
        isCheckboxDisabled(n) {
            const maxChecked = 6;
            return (
                this.selectedOptions.filter((checked) => checked).length >= maxChecked &&
                !this.selectedOptions.includes(n)
            );
        },
        isSelected(n) {
            // Check if the option is selected
            return this.selectedOptions.includes(n);
        },
        // toggleSelection(n) {
        //     // Manually toggle the selected option when a checkbox is clicked
        //     if (this.isSelected(n)) {
        //         // Remove the option if it was already selected
        //         this.selectedOptions = this.selectedOptions.filter(
        //             (selectedOptions) => selectedOptions !== option
        //         );
        //     } else {
        //         // Add the option if it was not selected
        //         this.selectedOptions.push(n);
        //     }
        // }
    }
};
</script>
  