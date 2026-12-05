
// Находит ВСЕ ротаторы на странице и запускает каждый независимо
document.querySelectorAll('.rotator').forEach((rotator) => {
  const cases = rotator.querySelectorAll('.rotator__case');
  if (cases.length === 0) return; // пустой контейнер — пропускаем
 
  let current = 0;
 
  // Ищем уже активный элемент, чтобы начать с него, а не всегда с нуля
  cases.forEach((el, i) => {
    if (el.classList.contains('rotator__case_active')) current = i;
  });
 
  setInterval(() => {
    cases[current].classList.remove('rotator__case_active'); // убираем класс с текущего
    current = (current + 1) % cases.length; // следующий, с зацикливанием
    cases[current].classList.add('rotator__case_active'); // ставим класс на следующий
  }, 1000);
});