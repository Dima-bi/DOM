
const book = document.getElementById('book');
const links = document.querySelectorAll('.font-size');
 
links.forEach(link => {
    link.addEventListener('click', e => {
        e.preventDefault();
 
        // 1. Активный класс — только нажатому элементу
        links.forEach(l => l.classList.remove('font-size_active'));
        link.classList.add('font-size_active');
 
        // 2. Класс размера на .book
        const size = link.dataset.size;
        book.classList.remove('book_fs-small', 'book_fs-big');
        if (size === 'small') book.classList.add('book_fs-small');
        if (size === 'big') book.classList.add('book_fs-big');
        // 'normal' — без дополнительных классов
    });
});
 