# Примеры кода Paged 3.4 #

### Пример 1: ###

PHP код:

```php
include 'PagedNumbers.php';
$paged = PagedNumbers::create(10);

if (isset($_GET['page'])) {
	$paged->setActive($_GET['page']);
}

// список страниц
foreach ($paged->getList() as $num) {
	// это активная страница
	if ($num == $paged->getActive()) {
		echo '<span>'.$num.'</span>';
	} else {
		echo '<a href="?page='.$num.'" title="Page '.$num.'">'.$num.'</a>';
	}
}
```

Результирующий HTML код:

```html
<span>1</span>
<a href="?page=2" title="Page 2">2</a>
<a href="?page=3" title="Page 3">3</a>
<a href="?page=4" title="Page 4">4</a>
<a href="?page=5" title="Page 5">5</a>
<a href="?page=6" title="Page 6">6</a>
<a href="?page=7" title="Page 7">7</a>
<a href="?page=8" title="Page 8">8</a>
<a href="?page=9" title="Page 9">9</a>
<a href="?page=10" title="Page 10">10</a>
```

### Пример 2: ###

PHP код:

```php
include 'PagedNumbers.php';

try {
	$paged = PagedNumbers::create(10)
		// длинна списка страниц
		->setListLength(5);

	if (isset($_GET['page'])) {
		$paged->setActive($_GET['page']);
	}

} catch (Exception $e) {
	// при составлении структуры допущена ошибка
	exit('Error: '.$e->getMessage());
}

// список страниц не пустой
if (!$paged->isEmptyList()) {

	// предыдущая страница
	if ($paged->getPrevious()) {
		echo '<a href="?page='.$paged->getPrevious().'" title="Prev">Prev</a>';
	} else {
		echo '<span>Prev</span>';
	}

	// список страниц
	foreach ($paged->getList() as $num) {
		// это активная страница
		if ($num == $paged->getActive()) {
			echo '<span>'.$num.'</span>';
		} else {
			echo '<a href="?page='.$num.'" title="Page '.$num.'">'.$num.'</a>';
		}
	}

	// следующая страница
	if ($paged->getNext()) {
		echo '<a href="?page='.$paged->getNext().'" title="Next">Next</a>';
	} else {
		echo '<span>Next</span>';
	}
}
```

Результирующий HTML код:

```html
<span>Prev</span>
<a href="?page=1" title="Page 1">1</a>
<a href="?page=2" title="Page 2">2</a>
<a href="?page=3" title="Page 3">3</a>
<a href="?page=4" title="Page 4">4</a>
<a href="?page=5" title="Page 5">5</a>
<a href="?page=2" title="Next">Next</a>
```

### Пример 3: ###

PHP код:

```php
include 'PagedLinks.php';

try {
	$paged = PagedLinks::create(10);
		// длинна списка страниц
		->setListLength(5);

} catch (Exception $e) {
	// при составлении структуры допущена ошибка
	exit('Error: '.$e->getMessage());
}


// список страниц не пустой
if (!$paged->isEmptyList()) {

	// предыдущая страница
	if (!$paged->isVisible($paged->getFirst())) {
		echo '<a href="'.$paged->getFirstLink().'" title="First page">'
			.$paged->getFirst().'</a>...';
	}

	// список страниц
	foreach ($paged->getListLinks() as $num=>$link) {
		// это активная страница
		if ($num == $paged->getActive()) {
			echo '<span>'.$num.'</span>';
		} else {
			echo '<a href="'.$link.'" title="Page '.$num.'">'.$num.'</a>';
		}
	}

	// следующая страница
	if (!$paged->isVisible($paged->getLast())) {
		echo '...<a href="'.$paged->getLastLink().'" title="Last page">'
			.$paged->getLast().'</a>';
	}
}
?>
```

Результирующий HTML код:

```html
<a href="http://mydomain/?p=1" title="First page">1</a>
<!-- ... -->
<span>1</span>
<a href="http://mydomain/?p=2" title="Page 2">2</a>
<a href="http://mydomain/?p=3" title="Page 3">3</a>
<a href="http://mydomain/?p=4" title="Page 4">4</a>
<a href="http://mydomain/?p=5" title="Page 5">5</a>
<!-- ... -->
<a href="http://mydomain/?p=5" title="Last page">
```