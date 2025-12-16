<script>
	import { goto } from '$app/navigation';
</script>

<div class="min-h-screen bg-gradient-to-br from-slate-50 via-blue-50 to-purple-50">
	<!-- Hero Section -->
	<div class="relative overflow-hidden">
		<!-- Decorative background elements -->
		<div class="absolute inset-0 overflow-hidden pointer-events-none">
			<div class="absolute -top-40 -right-40 w-80 h-80 bg-purple-300 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-blob"></div>
			<div class="absolute -bottom-40 -left-40 w-80 h-80 bg-blue-300 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-blob animation-delay-2000"></div>
			<div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-80 h-80 bg-pink-300 rounded-full mix-blend-multiply filter blur-xl opacity-20 animate-blob animation-delay-4000"></div>
		</div>

		<div class="relative flex flex-col items-center justify-center min-h-[calc(100vh-4rem)] px-4 py-20">
			<div class="max-w-6xl w-full">
				<!-- Header -->
				<div class="text-center mb-16 space-y-6">
					<div class="inline-block">
						<h1 class="text-6xl md:text-7xl lg:text-8xl font-extrabold mb-4">
							<span class="bg-gradient-to-r from-blue-600 via-purple-600 to-pink-600 bg-clip-text text-transparent animate-gradient">
								🛍️ Tienda Online
							</span>
						</h1>
					</div>
					<p class="text-xl md:text-2xl text-gray-700 max-w-2xl mx-auto font-medium">
						Gestiona tus productos o realiza pedidos de forma sencilla e intuitiva
					</p>
					<div class="flex items-center justify-center gap-2 pt-4">
						<span class="w-2 h-2 bg-green-500 rounded-full animate-pulse"></span>
						<span class="text-sm text-gray-600 font-medium">Sistema en línea</span>
					</div>
				</div>

				<!-- Main Action Cards -->
				<div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto mb-20">
					<!-- Seller Card -->
					<button 
						onclick={() => goto('/seller')}
						class="group relative overflow-hidden bg-white rounded-3xl shadow-2xl hover:shadow-3xl transition-all duration-500 transform hover:-translate-y-3 border-2 border-transparent hover:border-green-400"
					>
						<!-- Gradient overlay on hover -->
						<div class="absolute inset-0 bg-gradient-to-br from-green-500/10 to-emerald-600/10 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
						
						<!-- Content -->
						<div class="relative z-10 p-10">
							<!-- Icon -->
							<div class="mb-6 flex items-center justify-center">
								<div class="w-24 h-24 bg-gradient-to-br from-green-500 to-emerald-600 rounded-2xl flex items-center justify-center text-5xl transform group-hover:scale-110 group-hover:rotate-6 transition-all duration-500 shadow-lg">
									👤
								</div>
							</div>
							
							<!-- Text -->
							<h2 class="text-3xl font-bold text-gray-800 mb-3 group-hover:text-green-600 transition-colors">
								Área de Vendedor
							</h2>
							<p class="text-gray-600 text-lg mb-6 leading-relaxed">
								Gestiona tus artículos, controla el inventario y visualiza todos los pedidos recibidos
							</p>
							
							<!-- Features -->
							<div class="space-y-2 text-left">
								<div class="flex items-center text-gray-700">
									<span class="text-green-500 mr-2">✓</span>
									<span class="text-sm">Agregar y eliminar productos</span>
								</div>
								<div class="flex items-center text-gray-700">
									<span class="text-green-500 mr-2">✓</span>
									<span class="text-sm">Control de stock en tiempo real</span>
								</div>
								<div class="flex items-center text-gray-700">
									<span class="text-green-500 mr-2">✓</span>
									<span class="text-sm">Visualización de pedidos</span>
								</div>
							</div>

							<!-- Arrow indicator -->
							<div class="mt-8 flex items-center text-green-600 font-semibold group-hover:translate-x-2 transition-transform">
								<span>Acceder ahora</span>
								<svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
								</svg>
							</div>
						</div>

						<!-- Shine effect -->
						<div class="absolute inset-0 -translate-x-full group-hover:translate-x-full transition-transform duration-1000 bg-gradient-to-r from-transparent via-white/20 to-transparent"></div>
					</button>

					<!-- Customer Card -->
					<button 
						onclick={() => goto('/customer')}
						class="group relative overflow-hidden bg-white rounded-3xl shadow-2xl hover:shadow-3xl transition-all duration-500 transform hover:-translate-y-3 border-2 border-transparent hover:border-blue-400"
					>
						<!-- Gradient overlay on hover -->
						<div class="absolute inset-0 bg-gradient-to-br from-blue-500/10 to-purple-600/10 opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
						
						<!-- Content -->
						<div class="relative z-10 p-10">
							<!-- Icon -->
							<div class="mb-6 flex items-center justify-center">
								<div class="w-24 h-24 bg-gradient-to-br from-blue-500 to-purple-600 rounded-2xl flex items-center justify-center text-5xl transform group-hover:scale-110 group-hover:rotate-6 transition-all duration-500 shadow-lg">
									🛒
								</div>
							</div>
							
							<!-- Text -->
							<h2 class="text-3xl font-bold text-gray-800 mb-3 group-hover:text-blue-600 transition-colors">
								Área de Cliente
							</h2>
							<p class="text-gray-600 text-lg mb-6 leading-relaxed">
								Explora nuestro catálogo de productos y realiza pedidos de manera rápida y segura
							</p>
							
							<!-- Features -->
							<div class="space-y-2 text-left">
								<div class="flex items-center text-gray-700">
									<span class="text-blue-500 mr-2">✓</span>
									<span class="text-sm">Catálogo completo de productos</span>
								</div>
								<div class="flex items-center text-gray-700">
									<span class="text-blue-500 mr-2">✓</span>
									<span class="text-sm">Pedidos en pocos clics</span>
								</div>
								<div class="flex items-center text-gray-700">
									<span class="text-blue-500 mr-2">✓</span>
									<span class="text-sm">Seguimiento en tiempo real</span>
								</div>
							</div>

							<!-- Arrow indicator -->
							<div class="mt-8 flex items-center text-blue-600 font-semibold group-hover:translate-x-2 transition-transform">
								<span>Acceder ahora</span>
								<svg class="w-5 h-5 ml-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
								</svg>
							</div>
						</div>

						<!-- Shine effect -->
						<div class="absolute inset-0 -translate-x-full group-hover:translate-x-full transition-transform duration-1000 bg-gradient-to-r from-transparent via-white/20 to-transparent"></div>
					</button>
				</div>

				<!-- Features Section -->
				<div class="mt-20">
					<div class="text-center mb-12">
						<h3 class="text-3xl font-bold text-gray-800 mb-3">¿Por qué elegirnos?</h3>
						<p class="text-gray-600">Una experiencia completa y confiable</p>
					</div>
					
					<div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
						<!-- Feature 1 -->
						<div class="bg-white/80 backdrop-blur-sm rounded-2xl p-8 shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 border border-gray-100">
							<div class="w-16 h-16 bg-gradient-to-br from-yellow-400 to-orange-500 rounded-xl flex items-center justify-center text-3xl mb-4 mx-auto shadow-md">
								✨
							</div>
							<h4 class="text-xl font-bold text-gray-800 mb-2 text-center">Fácil de usar</h4>
							<p class="text-gray-600 text-center text-sm">Interfaz intuitiva diseñada para que cualquier persona pueda usarla sin complicaciones</p>
						</div>

						<!-- Feature 2 -->
						<div class="bg-white/80 backdrop-blur-sm rounded-2xl p-8 shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 border border-gray-100">
							<div class="w-16 h-16 bg-gradient-to-br from-blue-400 to-cyan-500 rounded-xl flex items-center justify-center text-3xl mb-4 mx-auto shadow-md">
								🚀
							</div>
							<h4 class="text-xl font-bold text-gray-800 mb-2 text-center">Rápido</h4>
							<p class="text-gray-600 text-center text-sm">Procesamiento instantáneo de pedidos y actualizaciones en tiempo real</p>
						</div>

						<!-- Feature 3 -->
						<div class="bg-white/80 backdrop-blur-sm rounded-2xl p-8 shadow-lg hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 border border-gray-100">
							<div class="w-16 h-16 bg-gradient-to-br from-green-400 to-emerald-500 rounded-xl flex items-center justify-center text-3xl mb-4 mx-auto shadow-md">
								🔒
							</div>
							<h4 class="text-xl font-bold text-gray-800 mb-2 text-center">Seguro</h4>
							<p class="text-gray-600 text-center text-sm">Tus datos y transacciones están protegidos con los más altos estándares de seguridad</p>
						</div>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	@keyframes blob {
		0%, 100% {
			transform: translate(0, 0) scale(1);
		}
		33% {
			transform: translate(30px, -50px) scale(1.1);
		}
		66% {
			transform: translate(-20px, 20px) scale(0.9);
		}
	}

	.animate-blob {
		animation: blob 7s infinite;
	}

	.animation-delay-2000 {
		animation-delay: 2s;
	}

	.animation-delay-4000 {
		animation-delay: 4s;
	}

	@keyframes gradient {
		0%, 100% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
	}

	.animate-gradient {
		background-size: 200% 200%;
		animation: gradient 3s ease infinite;
	}
</style>
