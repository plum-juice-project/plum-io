<script setup lang="ts">
import UsefulLinks from './UsefulLinks.vue';
import Sponsors from './Sponsors.vue';
</script>

<template>
    <footer class="footer-container">
        <div class="flex flex-row items-start justify-between w-full mb-8 small-device">
            <div class="footer-left gap-10">
                
                <div class="footer-heading20">
                    <h2 class="footer-title">PlumJuice</h2>
                    <div class="w-full text-3xl md:text-4xl">
                        <UsefulLinks :linkedin="true" />
                    </div>
                    
                </div>

                <div class="footer-heading20 mb-10">
                    <h2 class="footer-title">Sponsors</h2>
                    <div class="w-full text-3xl md:text-6xl">
                        <Sponsors :scale="2" />
                    </div>
                </div>
            </div>
            <div class="footer-right">
                <div class="footer-list1">
                    <h3 class="footer-heading">Site</h3>
                    <div class="footer-items1">
                        <NuxtLink class="footer-link " to="/">Home</NuxtLink>
                        <NuxtLink class="footer-link " to="/partners">Partners</NuxtLink>
                        <NuxtLink class="footer-link " to="/blog">Blog</NuxtLink>
                        <NuxtLink class="footer-link " to="/contacts">Contacts</NuxtLink>
                    </div>
                </div>
                <div class="footer-list2">
                    <h3 class="footer-heading">Competitions</h3>
                    <div class="footer-items2">
                        <NuxtLink class="footer-link" to="/competitions/scc-connect-26">SCC Connect 26</NuxtLink>
                        <NuxtLink class="footer-link" to="/competitions/sbcc-26">SBCC 26</NuxtLink>
                        <NuxtLink class="footer-link" to="/competitions/indyscc-25">IndySCC 25</NuxtLink>
                    </div>
                </div>
                <div class="footer-list2">
                    <h3 class="footer-heading">Projects</h3>
                    <div class="footer-items2">
                        <NuxtLink class="footer-link" to="/blog/a_scalable_raspberry_pi_cluster">Raspberry Pi Cluster</NuxtLink>
                        <NuxtLink class="footer-link" to="/blog/we_really_did_it!">Hackathon</NuxtLink>
                    </div>
                </div>
                <div class="footer-list2">
                    <h3 class="footer-heading">Team</h3>
                    <div class="footer-items2">
                        <NuxtLink class="footer-link" to="/team">Founders</NuxtLink>
                        <NuxtLink class="footer-link" to="/competitive-team">Competitive Team</NuxtLink>
                        <!-- <NuxtLink class="footer-link  unavaible" to="#footer">Licenses</NuxtLink> -->
                    </div>
                </div>
            </div>
        </div>
        <span class="footer-copyright">© 2024-2026 Plum Juice. All Rights Reserved.</span>
    </footer>
</template>

<style>
.footer-container {
    width: 100%;
    display: flex;
    align-items: flex-start;
    flex-direction: column;
    justify-content: space-between;

    /* side padding = the page margin, so the content lines up with the 70% page width */
    padding: var(--space-fiveunits) calc((100% - var(--page-width)) / 2);
    margin-bottom: var(--space-threeunits);

    /* same look as the "View on Github" button (.styled-link) */
    color: var(--background-100);
    background-color: var(--plum-purple-600);
    border: 1px solid var(--color-gray-black);
    box-shadow: 5px 6px 0px 0px #000000;
}


.footer-left {
    width: 50%;
    padding-right: var(--space-threeunits);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-right {
    /* the four link columns sit in a tidy 2 x 2 grid */
    width: 50%;
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--space-threeunits) var(--space-twounits);
    align-items: start;
    color: var(--background-100);
}

/* social icons are white by default (UsefulLinks), black on the purple footer */
.footer-container .text-white {
    color: var(--background-100);
}

.footer-items1 {
    gap: var(--space-oneunit);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-items2 {
    gap: var(--space-oneunit);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-heading20 {
    gap: var(--space-twounits);
    display: flex;
    align-items: flex-start;
    flex-direction: column;

    width: 100%;
}

.footer-heading {
    color: var(--background-100);
    font-size: 24px;
    font-style: normal;
    font-weight: 600;
}

.footer-title {
    color: var(--background-100);
    font-size: 32px;
    font-style: normal;
    font-weight: 600;
}

.footer-list1 {
    gap: var(--space-oneandhalfunits);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-list2 {
    gap: var(--space-oneandhalfunits);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-items2 {
    gap: var(--space-oneunit);
    display: flex;
    align-items: flex-start;
    flex-direction: column;
}

.footer-link {
    color: var(--background-100);
    transition: 0.3s;
    font-size: 18px;
    font-weight: 500;
    line-height: 24px;
}

.footer-link:hover {
    opacity: 0.5;
}

.footer-copyright {
    font-size: 0.8em;
    color: var(--background-100);
    margin-bottom: 1em;
}

@media (max-width: 767px) {
        .footer-container {
            padding: var(--space-threeunits) calc((100% - var(--page-width-mobile)) / 2);
        }
}

/* stack the footer on tablets and phones so the icon row fits on one line */
@media (max-width: 991px) {

        .small-device{
            width: 100%;
            display: flex;
            flex-direction: column;
        }


        .footer-left {
            width: 100%;
            padding-right: 0;
            margin-bottom: var(--space-twounits);
        }

        .footer-title {
            font-size: 24px;
        }

        .footer-heading20 {
            gap: var(--space-oneunit);
        }

        .footer-items1,
        .footer-items2 {
            gap: var(--space-halfunit);
        }

        .footer-link {
            font-size: 16px;
        }

        .footer-right {
            width: 100%;
            gap: var(--space-twounits) var(--space-oneandhalfunits);
        }

        .footer-list1,
        .footer-list2 {
            gap: var(--space-oneunit);
        }
}
</style>
