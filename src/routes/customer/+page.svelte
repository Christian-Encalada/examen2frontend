<script>
	import { onMount } from 'svelte';

	const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

	let items = $state([]);
	let selectedItem = $state(null);
	let quantity = $state(1);
	let customerData = $state({
		name: '',
		address: '',
		phone: ''
	});
	let loading = $state(false);
	let error = $state('');
	let success = $state('');

	onMount(() => {
		loadItems();
	});

	async function loadItems() {
		try {
			const response = await fetch(`${API_URL}/items`);
			items = await response.json();
		} catch (err) {
			error = 'Error cargando artículos: ' + err.message;
		}
	}

	async function placeOrder() {
		if (!selectedItem) {
			error = 'Por favor seleccione un artículo';
			return;
		}

		if (!customerData.name || !customerData.address || !customerData.phone) {
			error = 'Por favor complete todos sus datos';
			return;
		}

		if (quantity < 1 || quantity > selectedItem.stock) {
			error = `Cantidad inválida. Stock disponible: ${selectedItem.stock}`;
			return;
		}

		loading = true;
		error = '';
		success = '';

		try {
			const response = await fetch(`${API_URL}/orders`, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({
					itemId: selectedItem.id,
					quantity: quantity,
					customerName: customerData.name,
					customerAddress: customerData.address,
					customerPhone: customerData.phone
				})
			});

			if (!response.ok) {
				const data = await response.json();
				throw new Error(data.message || 'Error al crear pedido');
			}

			success = '🎉 ¡Pedido realizado con éxito!';
			selectedItem = null;
			quantity = 1;
			customerData = { name: '', address: '', phone: '' };
			await loadItems();
			
			// Scroll to top para ver el mensaje
			window.scrollTo({ top: 0, behavior: 'smooth' });
		} catch (err) {
			error = 'Error al realizar pedido: ' + err.message;
		} finally {
			loading = false;
		}
	}

	function selectItem(item) {
		if (item.stock === 0) return;
		selectedItem = item;
		quantity = 1;
		error = '';
		success = '';
	}
	
	let totalPrice = $derived(selectedItem ? (selectedItem.price * quantity).toFixed(2) : '0.00');
</script>

<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
	<div class="mb-8">
		<h1 class="text-4xl font-bold bg-gradient-to-r from-blue-600 to-purple-600 bg-clip-text text-transparent">
			🛒 Realizar Pedido
		</h1>
		<p class="text-gray-600 mt-2">Explora nuestros productos y realiza tu pedido</p>
	</div>

	{#if error}
		<div class="mb-6 bg-red-50 border-l-4 border-red-500 p-4 rounded-lg shadow-sm animate-shake">
			<div class="flex items-center">
				<span class="text-red-500 text-xl mr-3">⚠️</span>
				<p class="text-red-700">{error}</p>
			</div>
		</div>
	{/if}

	{#if success}
		<div class="mb-6 bg-green-50 border-l-4 border-green-500 p-4 rounded-lg shadow-sm">
			<div class="flex items-center">
				<span class="text-green-500 text-xl mr-3">✅</span>
				<p class="text-green-700 font-semibold">{success}</p>
			</div>
		</div>
	{/if}

	<div class="grid lg:grid-cols-3 gap-8">
		<!-- Catálogo de Productos -->
		<div class="lg:col-span-2">
			<div class="bg-white rounded-2xl shadow-xl p-6 border border-gray-100">
				<h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
					<span class="text-3xl mr-3">🏪</span>
					Artículos Disponibles
				</h2>
				
				<div class="grid sm:grid-cols-2 gap-6">
					{#each items as item (item.id)}
						<button
							onclick={() => selectItem(item)}
							disabled={item.stock === 0}
							class="text-left bg-gradient-to-br from-white to-gray-50 border-2 rounded-xl p-6 transition-all duration-300 transform hover:-translate-y-1 disabled:opacity-50 disabled:cursor-not-allowed
							{selectedItem?.id === item.id ? 'border-blue-500 shadow-2xl ring-4 ring-blue-200' : 'border-gray-200 hover:border-blue-300 hover:shadow-xl'}"
						>
							<div class="flex justify-between items-start mb-3">
								<h3 class="text-lg font-bold text-gray-800">{item.name}</h3>
								{#if selectedItem?.id === item.id}
									<span class="bg-blue-500 text-white text-xs px-2 py-1 rounded-full">✓ Seleccionado</span>
								{/if}
							</div>
							
							<p class="text-gray-600 text-sm mb-4 min-h-[2.5rem]">{item.description || 'Sin descripción'}</p>
							
							<div class="flex justify-between items-center">
								<span class="text-2xl font-bold text-blue-600">${item.price}</span>
								<span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold
									{item.stock > 10 ? 'bg-green-100 text-green-700' : item.stock > 0 ? 'bg-yellow-100 text-yellow-700' : 'bg-red-100 text-red-700'}">
									{item.stock === 0 ? '❌ Sin stock' : `📦 ${item.stock} disponibles`}
								</span>
							</div>
						</button>
					{:else}
						<div class="col-span-full text-center py-12">
							<div class="text-6xl mb-4">🏪</div>
							<p class="text-gray-500 text-lg">No hay artículos disponibles</p>
							<p class="text-gray-400 text-sm">Vuelve más tarde</p>
						</div>
					{/each}
				</div>
			</div>
		</div>

		<!-- Formulario de Pedido -->
		<div class="lg:col-span-1">
			<div class="bg-white rounded-2xl shadow-xl p-6 border border-gray-100 sticky top-4">
				<h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
					<span class="text-3xl mr-3">📋</span>
					Tu Pedido
				</h2>

				{#if selectedItem}
					<div class="bg-gradient-to-br from-blue-50 to-purple-50 rounded-xl p-4 mb-6 border border-blue-200">
						<h3 class="font-bold text-gray-800 mb-2">{selectedItem.name}</h3>
						<div class="flex justify-between items-center">
							<span class="text-gray-600">Precio unitario:</span>
							<span class="text-xl font-bold text-blue-600">${selectedItem.price}</span>
						</div>
					</div>

					<form onsubmit={(e) => { e.preventDefault(); placeOrder(); }} class="space-y-4">
						<div>
							<label for="quantity" class="block text-sm font-semibold text-gray-700 mb-2">
								Cantidad
							</label>
							<input
								id="quantity"
								type="number"
								bind:value={quantity}
								min="1"
								max={selectedItem.stock}
								class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-blue-500 focus:ring focus:ring-blue-200 transition-all outline-none text-center text-xl font-bold"
								required
							/>
						</div>

						<div class="bg-gradient-to-r from-green-100 to-emerald-100 rounded-xl p-4 border-2 border-green-300">
							<div class="text-center">
								<p class="text-sm text-gray-600 mb-1">Total a Pagar</p>
								<p class="text-3xl font-bold text-green-600">${totalPrice}</p>
							</div>
						</div>

						<div class="border-t-2 border-gray-200 pt-4">
							<h3 class="font-bold text-gray-800 mb-4">📝 Datos de Entrega</h3>
							
							<div class="space-y-3">
								<div>
									<label for="customerName" class="block text-sm font-semibold text-gray-700 mb-1">
										Nombre Completo *
									</label>
									<input
										id="customerName"
										type="text"
										bind:value={customerData.name}
										placeholder="Juan Pérez"
										class="w-full px-4 py-2 border-2 border-gray-200 rounded-lg focus:border-blue-500 focus:ring focus:ring-blue-200 transition-all outline-none"
										required
									/>
								</div>

								<div>
									<label for="customerAddress" class="block text-sm font-semibold text-gray-700 mb-1">
										Dirección *
									</label>
									<input
										id="customerAddress"
										type="text"
										bind:value={customerData.address}
										placeholder="Calle 123, Ciudad"
										class="w-full px-4 py-2 border-2 border-gray-200 rounded-lg focus:border-blue-500 focus:ring focus:ring-blue-200 transition-all outline-none"
										required
									/>
								</div>

								<div>
									<label for="customerPhone" class="block text-sm font-semibold text-gray-700 mb-1">
										Teléfono *
									</label>
									<input
										id="customerPhone"
										type="tel"
										bind:value={customerData.phone}
										placeholder="1234567890"
										class="w-full px-4 py-2 border-2 border-gray-200 rounded-lg focus:border-blue-500 focus:ring focus:ring-blue-200 transition-all outline-none"
										required
									/>
								</div>
							</div>
						</div>

						<button 
							type="submit" 
							disabled={loading || selectedItem.stock === 0}
							class="w-full bg-gradient-to-r from-blue-500 to-purple-600 hover:from-blue-600 hover:to-purple-700 disabled:from-gray-400 disabled:to-gray-500 text-white py-4 rounded-xl font-bold text-lg shadow-lg hover:shadow-xl transition-all duration-200 disabled:cursor-not-allowed"
						>
							{loading ? '⏳ Procesando...' : '🚀 Realizar Pedido'}
						</button>
					</form>
				{:else}
					<div class="text-center py-12">
						<div class="text-6xl mb-4">👈</div>
						<p class="text-gray-500">Selecciona un artículo</p>
						<p class="text-gray-400 text-sm">para comenzar tu pedido</p>
					</div>
				{/if}
			</div>
		</div>
	</div>
</div>
