<template>
  <header data-thq="navbar" class="home-navbar">
    <!-- <span class="home-logo1">Plum Juice</span> -->
    <RouterLink to="/" class="home-logo1">
      <NuxtImg src="/text-plum-light.png" alt="logo" class="text-logo1" />
    </RouterLink>
    <a
      role="button"
      tabindex="0"
      class="nav-link nav-toggle"
      aria-label="Menu"
      :aria-expanded="menuOpen"
      @click="menuOpen = !menuOpen"
      @keydown.enter="menuOpen = !menuOpen"
    >☰</a>
    <nav
      data-thq="navbar-nav-links"
      data-role="Nav"
      class="home-nav1"
      :class="{ 'home-nav1-open': menuOpen }"
    >
      <div class="nav-links-container">
        <NuxtLink to="/" class="nav-link" active-class="nav-link-is-active"
          >Home</NuxtLink
        >
        <div v-for="group in groups" :key="group.label" class="nav-dropdown">
          <a
            role="button"
            tabindex="0"
            class="nav-link"
            :class="{ 'nav-link-is-active': isGroupActive(group) }"
            :aria-expanded="openGroup === group.label"
            @click="toggleGroup(group.label)"
            @keydown.enter="toggleGroup(group.label)"
          >{{ group.label }}</a>
          <div v-show="openGroup === group.label" class="nav-dropdown-menu">
            <NuxtLink
              v-for="item in group.items"
              :key="item.to"
              :to="item.to"
              class="nav-link"
              active-class="nav-link-is-active"
              >{{ item.label }}</NuxtLink
            >
          </div>
        </div>
        <NuxtLink to="/partners" class="nav-link" active-class="nav-link-is-active"
          >Partners</NuxtLink
        >
        <NuxtLink to="/blog" class="nav-link" active-class="nav-link-is-active"
          >Blog</NuxtLink
        >
        <NuxtLink to="/contacts" class="nav-link" active-class="nav-link-is-active"
          >Contacts</NuxtLink
        >
      </div>
    </nav>
  </header>
</template>

<script>
export default {
  name: "NavBar",
  data() {
    return {
      menuOpen: false,
      openGroup: null,
      groups: [
        {
          label: "Competitions",
          items: [
            { label: "SCC Connect 26", to: "/competitions/scc-connect-26" },
            { label: "SBCC 26", to: "/competitions/sbcc-26" },
            { label: "IndySCC 25", to: "/competitions/indyscc-25" },
          ],
        },
        {
          label: "Projects",
          items: [
            { label: "Raspberry Pi Cluster", to: "/blog/a_scalable_raspberry_pi_cluster" },
            { label: "Hackathon", to: "/blog/we_really_did_it!" },
          ],
        },
        {
          label: "Team",
          items: [
            { label: "Founders", to: "/team" },
            { label: "Competitive Team", to: "/competitive-team" },
          ],
        },
      ],
    };
  },
  watch: {
    "$route.path"() {
      this.menuOpen = false;
      this.openGroup = null;
    },
  },
  mounted() {
    document.addEventListener("click", this.onOutsideClick);
  },
  beforeUnmount() {
    document.removeEventListener("click", this.onOutsideClick);
  },
  methods: {
    toggleGroup(label) {
      this.openGroup = this.openGroup === label ? null : label;
    },
    isGroupActive(group) {
      const path = decodeURI(this.$route.path).replace(/\/$/, "");
      return group.items.some((item) => item.to === path);
    },
    onOutsideClick(event) {
      if (!this.$el.contains(event.target)) {
        this.openGroup = null;
      }
    },
  },
};
</script>

<style>
.home-navbar {
  width: 100%;
  display: flex;
  padding-left: var(--space-threeunits);
  padding-right: var(--space-threeunits);
  /* align-items: center;  */
  margin: var(--space-threeunits) 0 0 0;
  justify-content: space-between;
}

.home-logo1 {
  width: 6em;
  height: 6em;
}

.text-logo1 {
  height: 100%;
}

.home-nav1 {
  color: #ffffff;
  display: flex;
  align-items: center;
  justify-content: center;
}

.nav-links-container {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-twounits);
  justify-content: center;
}

.nav-dropdown {
  position: relative;
}

.nav-dropdown > .nav-link,
.nav-toggle {
  cursor: pointer;
}

.nav-dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  z-index: 10;

  min-width: 100%;
  margin-top: var(--space-halfunit);
  padding: var(--space-halfunit);

  display: flex;
  flex-direction: column;
  gap: 4px;

  white-space: nowrap;
  background-color: var(--background-200);
  border-radius: 5px;
}

.nav-toggle {
  display: none;
  font-size: 1.5em;
  line-height: 1;
}

@media (max-width: 991px) {
  .home-navbar {
    flex-wrap: wrap;
    align-items: center;
  }

  .nav-toggle {
    display: inline-block;
  }

  .home-nav1 {
    display: none;
    width: 100%;
  }

  .home-nav1-open {
    display: flex;
  }

  .nav-links-container {
    width: 100%;
    flex-direction: column;
    align-items: stretch;
    gap: var(--space-halfunit);
    padding: var(--space-oneunit) 0;
  }

  .nav-dropdown > .nav-link {
    display: block;
  }

  .nav-dropdown-menu {
    position: static;
    margin-top: 0;
    padding: 0 0 0 var(--space-oneandhalfunits);
    background-color: transparent;
  }
}

@media (max-width: 767px) {
  .home-navbar {
    padding-left: var(--space-oneandhalfunits);
    padding-right: var(--space-oneandhalfunits);
  }

  .home-logo1 {
    width: 4.5em;
    height: 4.5em;
  }
}
</style>
