<script>
	let searchText = "";
	
	let books = [
		{ title: "Кобзар", author: "Тарас Шевченко", genre: "Поезія" },
		{ title: "Лісова пісня", author: "Леся Українка", genre: "Драма" },
		{ title: "Тіні забутих предків", author: "Михайло Коцюбинський", genre: "Повість" },
		{ title: "Мойсей", author: "Іван Франко", genre: "Поема" },
		{ title: "Захар Беркут", author: "Іван Франко", genre: "Історичний роман" },
		{ title: "Кайдашева сім’я", author: "Іван Нечуй-Левицький", genre: "Реалізм" }
	];

	function getFilteredBooks() {
		let text = searchText.toLowerCase();
		return books.filter(book =>
			book.title.toLowerCase().includes(text) ||
			book.author.toLowerCase().includes(text) ||
			book.genre.toLowerCase().includes(text)
		);
	}
</script>

<h1>📚 Пошук книжок</h1>

<label>
	Введіть назву, автора або жанр:
	<input type="text" bind:value={searchText} placeholder="Наприклад: драма або Франко" />
</label>

<ul>
	{#each getFilteredBooks() as book}
		<li>{book.title} — {book.author} ({book.genre})</li>
	{/each}
</ul>

{#if getFilteredBooks().length === 0}
	<p>Книг не знайдено.</p>
{/if}

<style>
	h1 {
		font-family: Arial, sans-serif;
		color: #333;
	}
	label {
		font-size: 18px;
	}
	input {
		margin-left: 10px;
		padding: 6px;
	}
	ul {
		margin-top: 15px;
	}
</style>
