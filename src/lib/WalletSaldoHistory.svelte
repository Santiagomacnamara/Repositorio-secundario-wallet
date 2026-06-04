<script lang="ts">
	export let listTransactions: any[] = [];
</script>

<div class="p-4">
	<div class="text-2xl font-bold mb-4 block px-4 py-2 font-medium text-center text-gray-700 rounded-t-lg dark:bg-gray-800 dark:text-white">
		Actividad
	</div>
	<ul>
		{#each listTransactions as transaccion}
			<li class="py-2 border-b border-gray-600 text-slate-300">
				{typeof transaccion === 'object' ? JSON.stringify(transaccion) : transaccion}
			</li>
		{:else}
			<li class="py-2 text-slate-400 text-center">No hay transacciones aún</li>
		{/each}
	</ul>
</div>
