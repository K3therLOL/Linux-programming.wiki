    document.addEventListener("DOMContentLoaded", function() {
      // Создаем элемент футера
      var footer = document.createElement("footer");
      footer.innerHTML = "<hr><p><strong>Footer:</strong><br>Author: Your Name<br>License: CC BY-SA 4.0<br>Last Updated: 2023-10-27</p>";

      // Добавляем футер в конец body (или в другое подходящее место)
      document.body.appendChild(footer); // Самый простой вариант, но может быть не оптимальным по стилю
    });