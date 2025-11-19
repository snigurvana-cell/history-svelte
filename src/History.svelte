<script>
  let darkTheme = false;

  function toggleTheme() {
    darkTheme = !darkTheme;
  }
</script>

<div class:dark={darkTheme} class="history-container">
  <button on:click={toggleTheme}>
    {darkTheme ? 'Світла тема' : 'Темна тема'}
  </button>

  <h1>Київська Русь — історична довідка</h1>
  <p>
    Київська Русь — середньовічна держава східних слов’ян (IX-XIII ст.).
  </p>

  <h3>Ключові події</h3>
  <ul>
    <li>Заснування Києва як центру влади</li>
    <li>Хрещення Русі у 988 році</li>
    <li>Розвиток культури й писемності</li>
    <li>Монгольська навала XIII століття</li>
  </ul>

  <p class="source">
    Джерело: <a href="https://uk.wikipedia.org/wiki/Київська_Русь" target="_blank" rel="noopener">Вікіпедія</a>
  </p>
</div>

<style>
.history-container {
  background: #f9f9f9;
  color: #222;
  padding: 1.5rem;
  border-radius: 8px;
  transition: background 0.3s, color 0.3s;
}

.history-container.dark {
  background: #121212;
  color: #f1f1f1;
}

button {
  background: #007bff;
  color: white;
  border: none;
  padding: 0.75rem 1.2rem;
  border-radius: 6px;
  cursor: pointer;
  margin-bottom: 1rem;
}

button:hover {
  background: #0056b3;
}

a {
  color: #007bff;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

.source {
  margin-top: 1.5rem;
  font-style: italic;
}
</style>
