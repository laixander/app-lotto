<template>
    <NuxtLayout>
        <template #main>
            <div class="wrapper wrapper-superlotto h-full grid grid-flow-row auto-rows-min gap-4 p-4">

                <div class="grid lg:grid-cols-8 gap-4">

                    <chizmis-logo />

                    <prize-poll title="Price Poll" prize="1,000,000.00" date="Dec 31" entry="5" />

                    <countdown-timer :targetDateProp="customTargetDate" />

                    <previous-draw title="Previous Draw" date="Dec 23" winners="1">
                        <draw-result v-for="drawresult in drawresults" :class="drawresult.color" :number="drawresult.number" />
                    </previous-draw>

                    <header-profile username="SonyaBlade214" balance="250" img-filename="avatar.png" />

                </div>

                <div class="grid lg:grid-cols-8 gap-4">

                    <div class="space-y-4">
                        <side-menus header="Play & Win">
                            <icon-dice />
                            <template #content>
                                <!-- <ItemGames v-for="(game, index) in games" :title="game.title">
                                    <component :is="game.icon" />
                                </ItemGames> -->
                                <item-games />
                            </template>
                        </side-menus>

                        <side-menus header="Winner">
                            <icon-smiley />
                            <template #content>
                                <item-winners prize="1,000,000.00" winners="1" date="Dec 23" />
                            </template>
                        </side-menus>
                    </div>

                    <div class="bg-black/75 backdrop-blur p-4 rounded lg:col-span-6 grid lg:grid-cols-3 gap-4">

                        <game-heading />

                        <mechanics-card gametitle="Super Lotto">
                            <mechanics-item v-for="mechanic in mechanics" :number="mechanic.number" :def="mechanic.def" :subdef="mechanic.subdef" />
                        </mechanics-card>

                        <card-ultralotto />
                        
                    </div>

                    <div class="space-y-4">
                        <side-menus header="Your Tickets" more="View More">
                            <icon-ticket />
                            <template #content>
                                <item-tickets v-for="ticket in tickets" :refnum="ticket.refnum" :date="ticket.date" />
                            </template>
                        </side-menus>

                        <side-menus header="Results History" more="View More">
                            <icon-trophy />
                            <template #content>
                                <item-results v-for="winner in winners" :winnum="winner.winnum" :date="winner.date" :winners="winner.winners + 'w'" />
                            </template>
                        </side-menus>
                    </div>

                </div>

                <item-modal :is-visible="showDialog" />

            </div>
        </template>
        <template #drawer>
            <item-tickets v-for="ticket in tickets" :refnum="ticket.refnum" :date="ticket.date" />
        </template>
    </NuxtLayout>
</template>

<script setup>
    import { ref } from 'vue'

    const tickets = ref(
        [
            {
                refnum: 'Ref 20231124-1630',
                date: 'Nov 24, 2023'
            },
            {
                refnum: 'Ref 20231121-0400',
                date: 'Nov 21, 2023'
            },
            {
                refnum: 'Ref 20231119-0400',
                date: 'Nov 19, 2023'
            }
        ]
    )

    const winners = ref(
        [
            {
                winnum: '10-11-24-32-35-41',
                date: 'Nov 24, 2023',
                winners: '2'
            },
            {
                winnum: '01-08-13-17-33-37',
                date: 'Nov 21, 2023',
                winners: '0'
            },
            {
                winnum: '04-16-18-21-24-29',
                date: 'Nov 19, 2023',
                winners: '1'
            }
        ]
    )

    const drawresults = ref(
        [
            {
                number: '25',
                color: 'bg-lime-500'
            },
            {
                number: '04',
                color: 'bg-yellow-500'
            },
            {
                number: '19',
                color: 'bg-blue-500'
            },
            {
                number: '07',
                color: 'bg-pink-500'
            },
            {
                number: '08',
                color: 'bg-teal-500'
            },
            {
                number: '36',
                color: 'bg-gray-500'
            },
        ]
    )

    const mechanics = ref(
        [
            {
                number: '01',
                def: 'Pick your winning numbers',
                subdef: 'Select 6 numbers only'
            },
            {
                number: '02',
                def: 'Enter your selected combination',
                subdef: 'You can enter up to 5 entries'
            },
            {
                number: '03',
                def: '..or use LP (Lucky Pick)',
                subdef: 'This select ramdom numbers'
            },
            {
                number: '04',
                def: 'Purchase your Super Lotto ticket',
                subdef: 'Each entry cost 10 to play'
            },
        ]
    )

    const customTargetDate = new Date("October 1, 2025 00:00:00").getTime();

    const showDialog = ref(true);
</script>