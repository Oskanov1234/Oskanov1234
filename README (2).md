<div align="center">

<img src="https://capsule-render.vercel.app/api?section=header&amp;type=waving&amp;height=115&amp;color=0%3A0B101C%2C55%3A20344D%2C100%3A332139&amp;text=%E5%A4%9C&amp;animation=fadeIn&amp;fontColor=CDE8FF&amp;fontSize=40&amp;fontAlignY=43" width="760" alt="Ночь">

<img src="https://media1.tenor.com/m/ygo9C9QZDP4AAAAd/anime-night.gif" width="760" alt="Кадр 1. Огни ночного города и мост, вид с крыши">

# Ахмед Осканов

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;size=23&amp;center=true&amp;vCenter=true&amp;color=BADEFF&amp;background=101725&amp;width=760&amp;height=55&amp;duration=3850&amp;pause=1850&amp;repeat=true&amp;lines=AHMED+OSKANOV%3BFRONT-END+%2F+WEB+DEVELOPMENT" width="760" alt="Ахмед Осканов · Веб-разработка">

Пишу код для веба. Собираю страницы, делаю адаптивную вёрстку и добавляю логику интерфейсов.

[Репозитории](https://github.com/Oskanov1234?tab=repositories) · [Мой стек](#мой-стек) · [Как я собираю страницу](#как-я-собираю-страницу) · [Пример JS](#пример-на-javascript) · [Активность](#активность)

</div>

---

## Мой стек

`HTML` · `CSS` · `JavaScript` · `Git`

| Технология | Что с ней делаю |
| --- | --- |
| **HTML** | Собираю структуру страниц, навигацию и формы. |
| **CSS** | Верстаю сетки на Grid и Flexbox, адаптирую страницы под разные экраны. |
| **JavaScript** | Добавляю поиск, фильтры, переключатели и обработку событий. |
| **Git и GitHub** | Веду историю изменений и работаю с репозиториями. |

---

## Как я собираю страницу

Сначала определяю, что человек должен найти или сделать на странице. Собираю основные блоки в HTML, затем выстраиваю сетку и проверяю, как она ведёт себя на телефоне. Когда структура готова, добавляю логику на JavaScript.

<div align="center">

<img src="https://media1.tenor.com/m/FP3KLUuiKOkAAAAd/computer-typing.gif" width="460" alt="Кадр 2. Руки печатают на клавиатуре ноутбука">

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;size=16&amp;center=true&amp;vCenter=true&amp;color=FFC5BB&amp;background=221923&amp;width=460&amp;height=55&amp;duration=3650&amp;pause=1500&amp;repeat=true&amp;lines=HTML++%2F++PAGE+STRUCTURE%3BCSS+++%2F++RESPONSIVE+LAYOUT" width="460" alt="HTML — структура страницы. CSS — адаптивная вёрстка">

</div>

---

### Как устроена страница с поиском

| В браузере | Что происходит |
| --- | --- |
| Открывается страница | Видны поле поиска и полный список. |
| Меняется запрос | Интерфейс показывает совпадения. |
| Совпадений нет | На месте списка появляется сообщение «Ничего не найдено». |
| Поле очищается | Список возвращается к исходному виду. |

### Что проверяю в интерфейсе

- **Мобильная вёрстка.** Текст читается, кнопки помещаются, а страница не прокручивается вбок.
- **Состояния.** У поиска есть понятный ответ при пустой выдаче, у формы — сообщение об ошибке и подтверждение отправки.
- **Клавиатура.** До ссылок, кнопок и полей можно добраться через Tab. Текущий фокус виден.
- **Анимация.** Движение помогает заметить изменение интерфейса. Для пользователей с включённым уменьшением движения в своих интерфейсах учитываю `prefers-reduced-motion`.

<div align="center">

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;size=16&amp;center=true&amp;vCenter=true&amp;color=A4E8CE&amp;background=101F22&amp;width=460&amp;height=55&amp;duration=3100&amp;pause=1700&amp;repeat=true&amp;lines=%3E+read+the+input%3B%3E+update+the+interface%3B%3E+render+the+result" width="460" alt="JavaScript: обработать ввод, обновить интерфейс, показать результат">

</div>

---

## Пример на JavaScript

Мини-фильтр для списка карточек. Убирает пробелы по краям запроса, ищет без учёта регистра и снова показывает все карточки, когда поле очищено.

```js
function filterCards(cards, query) {
  const term = query.trim().toLocaleLowerCase();

  return cards.filter(({ title }) =>
    title.toLocaleLowerCase().includes(term)
  );
}

const cards = [
  { title: "Сетка на CSS Grid" },
  { title: "Форма на HTML" },
  { title: "Поиск на JavaScript" },
];

console.log(filterCards(cards, " css "));
// [{ title: "Сетка на CSS Grid" }]
```

---

## Активность

<a href="https://github.com/Oskanov1234"><img src="https://github-readme-activity-graph.vercel.app/graph?username=Oskanov1234&amp;bg_color=101725&amp;color=E9D8E6&amp;line=BA95D6&amp;point=AED6F5&amp;area=true&amp;area_color=604976&amp;hide_border=true&amp;hide_title=true&amp;radius=12&amp;days=31&amp;height=260" width="760" alt="График публичных вкладов Oskanov1234 за 31 день"></a>

[Посмотреть вклад на GitHub](https://github.com/Oskanov1234?tab=overview)

---

<div align="center">

<img src="https://media1.tenor.com/m/PRnWQJQXNBIAAAAd/anime-city.gif" width="460" alt="Кадр 3. Дождь над крышами ночного города">

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;size=16&amp;center=true&amp;vCenter=true&amp;color=DBC3FC&amp;background=191423&amp;width=640&amp;height=55&amp;duration=4200&amp;pause=1900&amp;repeat=true&amp;lines=commit%3A+polish+the+UI%3Bcommit%3A+fix+the+mobile+layout%3Bcommit%3A+improve+keyboard+navigation" width="640" alt="Доработка интерфейса, мобильной вёрстки и навигации с клавиатуры">

[Смотреть репозитории на GitHub →](https://github.com/Oskanov1234?tab=repositories)

<sub>Источники кадров: <a href="https://tenor.com/view/anime-night-city-gif-14558515866440895742">город</a> · <a href="https://tenor.com/view/computer-typing-anime-aesthetic-gif-20174570">клавиатура</a> · <a href="https://tenor.com/view/anime-city-night-aesthetic-rain-gif-26005804">дождь</a></sub>

<img src="https://capsule-render.vercel.app/api?section=footer&amp;type=waving&amp;height=94&amp;color=0%3A0B101C%2C55%3A20344D%2C100%3A332139" width="760" alt="Сине-фиолетовая рамка">

</div>
