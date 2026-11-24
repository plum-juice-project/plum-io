<script>
export default {
    name: 'UsefulLinks',
    components: {
    },
    props: {
        linkedin: {
            type: Boolean,
            default: false
        }
    }
}
</script>

<template>
    <div class="grid gap-6 text-white" :class="linkedin ? 'grid-cols-6' : 'grid-cols-5 md:grid-cols-5 sm:grid-cols-2'">
        <a v-if="linkedin" href="https://www.linkedin.com/company/plumjuice/" target="_blank" rel="noopener noreferrer">
            <Icon name="icons:mdi-linkedin" />
        </a>
        <a href="https://github.com/plum-juice-project" target="_blank" rel="noopener noreferrer">
            <Icon name="icons:mdi-github" />
        </a>
        <a href="https://www.instagram.com/plumjuiceteam/" target="_blank" rel="noopener noreferrer">
            <Icon name="icons:mdi-instagram" />
        </a>
        <a href="https://t.me/plumjuiceteam/" target="_blank" rel="noopener noreferrer">
            <Icon name="icons:lineicons-telegram" />
        </a>
        <a href="https://www.paypal.com/pools/c/9a1rxxuhAY" target="_blank" rel="noopener noreferrer">
            <Icon name="icons:ic-baseline-paypal" />
        </a>
        <a href="https://www.patreon.com/PlumJuiceTeam?utm_campaign=creatorshare_creator" target="_blank"
            rel="noopener noreferrer">
            <Icon name="icons:ph-patreon-logo-fill" />
        </a>
    </div>
</template>


<style>
.socials-list {
    width: 100%;
    position: relative;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(20px, 1fr));

    gap: var(--space-twounits);
    grid-row-gap: .0em;

    margin:auto;
    color: #fff;
}

.socials-list a {
    display: flex;
    justify-content: center;
    align-items: center;
    text-decoration: none;
    color: #fff;
    margin: 0;
    padding: 0;
}


.socials-list a:hover {
    color: var(--plum-purple-700);
}
</style>