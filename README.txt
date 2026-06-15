document.querySelectorAll('a[href="#"]').forEach(link => {
  link.addEventListener('click', event => {
    event.preventDefault();
    alert('Substitua este botão pelo link correto da Amazon, KDP ou página interna.');
  });
});
