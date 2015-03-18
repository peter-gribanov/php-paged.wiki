# Примеры кода Paged 4.0.0

## Пример 1:

PHP код:

```php
use Paged\Facade;

require 'Facade.php';

// устанавливаем язык
Facade::setLangID('ru');

// инициализируем и указываем номер последней страницы
$menu = Facade::getMenu()->setLast(15);

// накладываем базовый вид и отрисовываем меню
Facade::setView($menu)->showPack();
```

Результирующий HTML код:

```html
<span>1</span>
<a href="?page=2" title="Страница 2">2</a>
<a href="?page=3" title="Страница 3">3</a>
<a href="?page=4" title="Страница 4">4</a>
<a href="?page=5" title="Страница 5">5</a>
<a href="?page=6" title="Страница 6">6</a>
<a href="?page=7" title="Страница 7">7</a>
<a href="?page=8" title="Страница 8">8</a>
<a href="?page=9" title="Страница 9">9</a>
<a href="?page=10" title="Страница 10">10</a>
```

## Пример 2:

PHP код:

```php
use Paged\Facade;

require 'Facade.php';

// устанавливаем язык
Facade::setLangID('ru');

// инициализируем
$menu = Facade::getMenu()
	// указываем длину списка
	->setListLength(5)
	// указываем название переменной
	->setVariable('p')
	// указываем номер последней страницы
	->setLast(15);

// приводит ссылки к абсолютным
$view = Facade::setView($menu, 'Links');
// отображает результат в списке ul, li
$view = Facade::setView($view, 'List');

// отрисовываем меню
$view->showPack();
```

Результирующий HTML код:

```html
<ul>
	<li><span>1</span></li>
	<li><a href="http://mydomain/?p=2" title="Страница 2">2</a></li>
	<li><a href="http://mydomain/?p=3" title="Страница 3">3</a></li>
	<li><a href="http://mydomain/?p=4" title="Страница 4">4</a></li>
	<li><a href="http://mydomain/?p=5" title="Страница 5">5</a></li>
</ul>
```

## Пример 3:

PHP код:

```php
use Paged\Facade;

require 'Facade.php';

// устанавливаем язык
Facade::setLangID('ru');

// инициализируем
$menu = Facade::getMenu()
	// указываем длину списка
	->setListLength(5)
	// указываем название переменной
	->setVariable('p')
	// указываем номер последней страницы
	->setLast(15);

// приводит ссылки к абсолютным
$view = Facade::setView($menu, 'Links');
// добавляет ссылки на следующую и предыдущую страницу
$view = Facade::setView($view, 'PreviousNext');
// добавляет ссылки на первую и последнюю страницу
$view = Facade::setView($view, 'FerstLast');
// отображает результат в списке ul, li
$view = Facade::setView($view, 'List');
// кэшируем вывод. обработка данных и отработка шаблона выполняется только один раз
// повторные вызовы вывода данных будут возвращать данные из кэша
$view = Facade::setView($view, 'Cache');

// отрисовываем меню
$view->showPack();
```

Результирующий HTML код:

```html
<ul>
	<li><span class="paged-ferst">Первая</span></li>
	<li><span class="paged-previous">Предыдущая</span></li>
	<li><span>1</span></li>
	<li><a href="http://paged/?p=2" title="Страница 2">2</a></li>
	<li><a href="http://paged/?p=3" title="Страница 3">3</a></li>
	<li><a href="http://paged/?p=4" title="Страница 4">4</a></li>
	<li><a href="http://paged/?p=5" title="Страница 5">5</a></li>
	<li><a href="http://paged/?p=2" title="Следующая страница" class="paged-next">Следующая</a></li>
	<li><a href="http://paged/?p=15" title="Последняя страница" class="paged-last">Последняя</a></li>
</ul>
```