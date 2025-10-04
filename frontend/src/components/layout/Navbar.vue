<script>
// import { RouterLink } from 'vue-router'

export default {
    name: 'Navbar'
}
</script>

<template>
<nav class="nav is-dark">
    <div class="navbar-brand">
        <router-link to="/" class="navbar-item">
            <strong>Saleslet</strong>
        </router-link>
    </div>

    <div class="navbar-menu">
        <div class="navbar-end">
            <div class="navbar-item">
                <div class="buttons">
                    <router-link to="/sign-up" class="button is-success">
                        <strong>Sign up</strong>
                    </router-link>
                    <router-link to="/sign-in" class="button is-light">
                        <strong>Sign in</strong>
                    </router-link>
                </div>
            </div>
        </div>
    </div>
</nav>
</template>