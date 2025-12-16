<script>
	import '../app.css';
	let { children } = $props();
</script>

<svelte:head>
	<title>Tienda Online</title>
</svelte:head>

<div class="min-h-screen bg-gradient-to-br from-blue-50 via-white to-purple-50">
	<nav class="bg-gradient-to-r from-blue-600 to-purple-600 shadow-lg">
		<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
			<div class="flex items-center justify-between h-16">
				<div class="flex items-center space-x-8">
					<a href="/" class="text-white text-xl font-bold hover:text-blue-100 transition-colors">
						🛍️ Tienda Online
					</a>
					<div class="hidden md:flex space-x-4">
						<a href="/seller" class="text-white hover:bg-white/20 px-4 py-2 rounded-lg transition-all duration-200 font-medium">
							👤 Vendedor
						</a>
						<a href="/customer" class="text-white hover:bg-white/20 px-4 py-2 rounded-lg transition-all duration-200 font-medium">
							🛒 Cliente
						</a>
					</div>
				</div>
			</div>
		</div>
	</nav>

	<main class="min-h-[calc(100vh-4rem)]">
		{@render children()}
	</main>
</div>
