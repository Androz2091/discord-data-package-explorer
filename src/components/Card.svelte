<script>
    export let name;
</script>

<div class="card {name}">
    <slot></slot>
</div>

<style>
    .card {
        background-color: #202225;
        border-radius: 10px;
        padding: 20px;
        /* A chart is drawn wider than a phone: without this, every card is as wide as it. */
        min-width: 0;
    }
    @media (min-width: 600px) {
        .card.first {
            grid-column: 4 / 8;
        }
        .card.second {
            grid-column: 8 / 12;
        }
        .card.third {
            grid-column: 1 / 6;
            grid-row: 2 / 3;
        }
        .card.dumpus {
            grid-column: 1 / 12;
        }
        .card.top-users {
            grid-column: 1 / 6;
        }
        .card.top-channels {
            grid-column: 6 / 12;
        }
        .card.top-servers {
            grid-column: 1 / 6;
        }
        .card.top-words {
            grid-column: 6 / 12;
        }
        .card.years {
            grid-column: 1 / 12;
        }
        .card.hours {
            grid-column: 6 / 12;
            grid-row: 2 / 3;
        }
        .card.profile {
            grid-column: 1 / 4;
        }
        .card.about {
            grid-column: 1 / 6;
        }
    }
</style>
