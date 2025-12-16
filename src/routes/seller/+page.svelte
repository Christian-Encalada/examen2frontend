<script>
	import { onMount } from 'svelte';

	const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000';

	let items = $state([]);
	let orders = $state([]);
	let showForm = $state(false);
	let newItem = $state({
		name: '',
		description: '',
		price: 0,
		stock: 0
	});
	let loading = $state(false);
	let error = $state('');
	let success = $state('');

	onMount(() => {
		loadItems();
		loadOrders();
	});

	async function loadItems() {
		try {
			const response = await fetch(`${API_URL}/items`);
			items = await response.json();
		} catch (err) {
			error = 'Error cargando artículos: ' + err.message;
		}
	}

	async function loadOrders() {
		try {
			const response = await fetch(`${API_URL}/orders`);
			orders = await response.json();
		} catch (err) {
			error = 'Error cargando pedidos: ' + err.message;
		}
	}

	async function addItem() {
		if (!newItem.name || newItem.price <= 0 || newItem.stock < 0) {
			error = 'Por favor complete todos los campos correctamente';
			return;
		}

		loading = true;
		error = '';

		try {
			const response = await fetch(`${API_URL}/items`, {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify(newItem)
			});

			if (!response.ok) throw new Error('Error al crear artículo');

			newItem = { name: '', description: '', price: 0, stock: 0 };
			showForm = false;
			success = '✅ Artículo creado exitosamente';
			setTimeout(() => success = '', 3000);
			await loadItems();
		} catch (err) {
			error = 'Error al agregar artículo: ' + err.message;
		} finally {
			loading = false;
		}
	}

	async function deleteItem(id) {
		if (!confirm('¿Está seguro de eliminar este artículo?')) return;

		try {
			const response = await fetch(`${API_URL}/items/${id}`, {
				method: 'DELETE'
			});

			if (!response.ok) throw new Error('Error al eliminar artículo');

			success = '✅ Artículo eliminado';
			setTimeout(() => success = '', 3000);
			await loadItems();
		} catch (err) {
			error = 'Error al eliminar: ' + err.message;
		}
	}
</script>

<div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
	<div class="mb-8">
		<h1 class="text-4xl font-bold bg-gradient-to-r from-green-600 to-emerald-600 bg-clip-text text-transparent">
			👤 Panel del Vendedor
		</h1>
		<p class="text-gray-600 mt-2">Gestiona tus productos y visualiza los pedidos</p>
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
			<p class="text-green-700">{success}</p>
		</div>
	{/if}

	<div class="bg-white rounded-2xl shadow-xl p-6 mb-8 border border-gray-100">
		<div class="flex justify-between items-center mb-6">
			<h2 class="text-2xl font-bold text-gray-800 flex items-center">
				<span class="text-3xl mr-3">📦</span>
				Mis Artículos
			</h2>
			<button 
				onclick={() => showForm = !showForm}
				class="bg-gradient-to-r from-green-500 to-emerald-600 hover:from-green-600 hover:to-emerald-700 text-white px-6 py-3 rounded-xl font-semibold shadow-lg hover:shadow-xl transition-all duration-200 transform hover:-translate-y-0.5"
			>
				{showForm ? '❌ Cancelar' : '➕ Agregar Artículo'}
			</button>
		</div>

		{#if showForm}
			<form onsubmit={(e) => { e.preventDefault(); addItem(); }} class="bg-gradient-to-br from-gray-50 to-gray-100 p-6 rounded-xl mb-6 space-y-4 border border-gray-200">
				<div class="grid md:grid-cols-2 gap-4">
					<div>
						<label for="item-name" class="block text-sm font-semibold text-gray-700 mb-2">Nombre del Artículo *</label>
						<input
							id="item-name"
							type="text"
							placeholder="Ej: Laptop HP"
							bind:value={newItem.name}
							class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-green-500 focus:ring focus:ring-green-200 transition-all outline-none"
							required
						/>
					</div>
					<div class="grid grid-cols-2 gap-4">
						<div>
							<label for="item-price" class="block text-sm font-semibold text-gray-700 mb-2">Precio ($) *</label>
							<input
								id="item-price"
								type="number"
								placeholder="0.00"
								bind:value={newItem.price}
								step="0.01"
								min="0"
								class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-green-500 focus:ring focus:ring-green-200 transition-all outline-none"
								required
							/>
						</div>
						<div>
							<label for="item-stock" class="block text-sm font-semibold text-gray-700 mb-2">Stock *</label>
							<input
								id="item-stock"
								type="number"
								placeholder="0"
								bind:value={newItem.stock}
								min="0"
								class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-green-500 focus:ring focus:ring-green-200 transition-all outline-none"
								required
							/>
						</div>
					</div>
				</div>
				<div>
					<label for="item-description" class="block text-sm font-semibold text-gray-700 mb-2">Descripción (opcional)</label>
					<textarea
						id="item-description"
						placeholder="Describe tu artículo..."
						bind:value={newItem.description}
						rows="3"
						class="w-full px-4 py-3 border-2 border-gray-200 rounded-lg focus:border-green-500 focus:ring focus:ring-green-200 transition-all outline-none resize-none"
					></textarea>
				</div>
				<button 
					type="submit" 
					disabled={loading}
					class="w-full bg-gradient-to-r from-green-500 to-emerald-600 hover:from-green-600 hover:to-emerald-700 disabled:from-gray-400 disabled:to-gray-500 text-white py-3 rounded-lg font-bold shadow-lg hover:shadow-xl transition-all duration-200 disabled:cursor-not-allowed"
				>
					{loading ? '⏳ Guardando...' : '💾 Guardar Artículo'}
				</button>
			</form>
		{/if}

		<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
			{#each items as item (item.id)}
				<div class="bg-gradient-to-br from-white to-gray-50 border-2 border-gray-200 rounded-xl p-6 hover:shadow-2xl hover:border-green-300 transition-all duration-300 transform hover:-translate-y-1">
					<div class="flex justify-between items-start mb-3">
						<h3 class="text-xl font-bold text-gray-800">{item.name}</h3>
						<span class="text-2xl font-bold text-green-600">${item.price}</span>
					</div>
					<p class="text-gray-600 mb-4 min-h-[3rem]">{item.description || 'Sin descripción'}</p>
					<div class="flex justify-between items-center mb-4">
						<span class="inline-flex items-center px-3 py-1 rounded-full text-sm font-semibold {item.stock > 10 ? 'bg-green-100 text-green-700' : item.stock > 0 ? 'bg-yellow-100 text-yellow-700' : 'bg-red-100 text-red-700'}">
							📦 Stock: {item.stock}
						</span>
					</div>
					<button 
						onclick={() => deleteItem(item.id)}
						class="w-full bg-gradient-to-r from-red-500 to-red-600 hover:from-red-600 hover:to-red-700 text-white py-2 rounded-lg font-semibold transition-all duration-200 shadow hover:shadow-lg"
					>
						🗑️ Eliminar
					</button>
				</div>
			{:else}
				<div class="col-span-full text-center py-12">
					<div class="text-6xl mb-4">📦</div>
					<p class="text-gray-500 text-lg">No hay artículos registrados</p>
					<p class="text-gray-400 text-sm">Agrega tu primer artículo para comenzar</p>
				</div>
			{/each}
		</div>
	</div>

	<div class="bg-white rounded-2xl shadow-xl p-6 border border-gray-100">
		<h2 class="text-2xl font-bold text-gray-800 mb-6 flex items-center">
			<span class="text-3xl mr-3">📋</span>
			Pedidos Recibidos
			{#if orders.length > 0}
				<span class="ml-3 bg-blue-500 text-white text-sm px-3 py-1 rounded-full">{orders.length}</span>
			{/if}
		</h2>
		<div class="space-y-4">
			{#each orders as order (order.id)}
				<div class="bg-gradient-to-r from-blue-50 to-purple-50 border-2 border-blue-200 rounded-xl p-6 hover:shadow-lg transition-all duration-200">
					<div class="flex flex-col md:flex-row md:justify-between md:items-start gap-4">
						<div class="flex-1">
							<div class="flex items-center mb-3">
								<span class="text-2xl mr-3">🛍️</span>
								<div>
									<h3 class="text-lg font-bold text-gray-800">{order.item?.name || 'Artículo no disponible'}</h3>
									<p class="text-sm text-gray-600">Cantidad: <span class="font-semibold text-blue-600">{order.quantity} unidades</span></p>
								</div>
							</div>
							<div class="bg-white rounded-lg p-4 space-y-2">
								<div class="flex items-start">
									<span class="text-gray-600 font-semibold mr-2">👤</span>
									<div>
										<span class="text-gray-500 text-sm">Cliente:</span>
										<p class="font-semibold text-gray-800">{order.customerName}</p>
									</div>
								</div>
								<div class="flex items-start">
									<span class="text-gray-600 font-semibold mr-2">📍</span>
									<div>
										<span class="text-gray-500 text-sm">Dirección:</span>
										<p class="font-semibold text-gray-800">{order.customerAddress}</p>
									</div>
								</div>
								<div class="flex items-start">
									<span class="text-gray-600 font-semibold mr-2">📞</span>
									<div>
										<span class="text-gray-500 text-sm">Teléfono:</span>
										<p class="font-semibold text-gray-800">{order.customerPhone}</p>
									</div>
								</div>
							</div>
						</div>
						<div class="text-right">
							<p class="text-sm text-gray-500 mb-2">📅 Fecha del pedido</p>
							<p class="font-semibold text-gray-700">{new Date(order.createdAt).toLocaleDateString()}</p>
							<p class="text-sm text-gray-600">{new Date(order.createdAt).toLocaleTimeString()}</p>
						</div>
					</div>
				</div>
			{:else}
				<div class="text-center py-12">
					<div class="text-6xl mb-4">📋</div>
					<p class="text-gray-500 text-lg">No hay pedidos todavía</p>
					<p class="text-gray-400 text-sm">Los pedidos aparecerán aquí cuando los clientes compren</p>
				</div>
			{/each}
		</div>
	</div>
</div>

