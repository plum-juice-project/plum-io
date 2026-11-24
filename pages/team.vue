<template>
    <section class="title-header">
        <div class="title-header-content">
            <div class="title-heading">
                <h2 class="title-header-title">Team</h2>
                <p class="title-paragraph blog-paragraph">
                    Meet the gang!
                    These are the cooks who made the Plum Juice.
                </p>
            </div>
            <div class="blog-heading2">
                <div class="blog-content2 team-header-img">
                    <NuxtImg src="/drinkself-plum.png" alt="" />
                </div>
            </div>
        </div>
    </section>
    <section class="content-body">
        <div class="team-list">
            <TeamCard v-for="member in team" :key="member.github_nickname" :member="member" />
        </div>
    </section>
</template>

<script>
import teamData from '~/assets/team.json'
export default {
    data() {
        return {
            team: teamData,
        }
    },
}
</script>

<style>
.team-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 1em 9em;

    align-items: start;
    justify-content: center;

    width: 100%;

    margin-bottom: 4em;
}

</style>