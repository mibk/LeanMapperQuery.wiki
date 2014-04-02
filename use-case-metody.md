Use case metody
===============

V jistých situacích je vhodné vytvořit si vlastní potomky *Query objektu* a v nich si nadefinovat vlastní *use case metody*. Důvody mohou být např. opakující se sekvence dotazů či větší kontrola nad použitými dotazy. Definování takových metod je jednoduché, nicméně je vhodné ukončit metodu řádkem `return $this;` v rámci zachování *[fluent rozhraní](http://en.wikipedia.org/wiki/Fluent_interface)*.

Příklad
-------

Nadefinujeme si *use case metodu*,

```php
class BookQuery extends LeanMapperQuery\Query
{
	public function restrictAvailable()
	{
		$this->where('@available', TRUE)
			->orderBy('@author.name');
		return $this;
	}
}
```

kterou potom následujícím způsobem použijeme.

```php
$query = new BookQuery;
$query->restrictAvailable();
$books = $this->bookRepository->find($query);
```

------

V těchto metodách není možné přistupovat k samotnému `LeanMapper\Fluent`, pokud bychom si chtěli dotaz upravit nad rámec možností [[základních příkazů|zakladni-prikazy]]. Pro takové situace je nutné nadefinovat si [[vlastní příkazy|vlastni-prikazy]].
