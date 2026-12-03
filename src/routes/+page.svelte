<script lang="ts">
	import FeaturedProducts from "#lib/components/FeaturedProducts.svelte";
	import Products from "#lib/components/Products.svelte";
	import ShopNavbar from "#lib/components/ShopNavbar.svelte";
        import TopNavbar from "#lib/components/TopNavbar.svelte";

</script>
<main>
    <section id="top-navbar">
        <TopNavbar />
    </section>
    <section id="hero-section">
        <div id="banner" class="flex items-center justify-center h-50 bg-blue-500">
            Le Banner
        </div>
    </section>
    <section id="shop-navbar">
        <ShopNavbar/>
    </section>
    <section id="featured-products">
        <FeaturedProducts/>
    </section>
    <section id="other-products">
        <Products/>
    </section>
</main>