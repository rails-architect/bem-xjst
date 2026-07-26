# bem-xjst
Декларативный шаблонизатор для браузера и сервера с использованием обычного синтаксиса JavaScript.

Этот репозиторий является форком [`bem/bem-xjst`](https://github.com/bem/bem-xjst) с поддержкой соглашения об именовании БЭМ **Two Dashes**.

## Соглашение об именовании Two Dashes

В этом форке `--` используется как разделитель между БЭМ-сущностью и именем модификатора.

```text
block--mod
block--mod_value
block__elem--mod
block__elem--mod_value
```

Разделителем между именем модификатора и его значением остаётся `_`.

Например, следующий BEMJSON:

```js
{
  block: 'button',
  mods: {
    disabled: true,
    theme: 'action'
  },
  content: {
    elem: 'icon',
    elemMods: {
      size: 'large'
    }
  }
}
```

будет преобразован в:

```html
<div class="button button--disabled button--theme_action">
  <div class="button__icon button__icon--size_large"></div>
</div>
```

В этом форке `--` **не используется** как разделитель между именем модификатора и его значением:

```text
block--mod--value
block__elem--mod--value
```

Используйте этот пакет вместе с соответствующим форком [`bem-core`](https://github.com/rails-architect/bem-core) и другими БЭМ-инструментами, настроенными на то же соглашение об именовании.

## Отличия от исходного проекта

В исходном проекте используется классическое соглашение об именовании БЭМ:

```text
block_mod
block_mod_value
block__elem_mod
block__elem_mod_value
```

В этом форке используется соглашение Two Dashes:

```text
block--mod
block--mod_value
block__elem--mod
block__elem--mod_value
```

Синтаксис шаблонов и формат входных данных BEMJSON остаются без изменений. Отличие относится только к генерируемым именам БЭМ-классов.

## Отличительные черты

### Шаблоны расширяемы: их можно переопределить или доопределить

Вы можете переопределить или расширить шаблоны, отвечающие за генерацию отдельных
частей вывода: HTML-тега, HTML-атрибутов или содержимого узла. Например:

```js
block('link')({ tag: 'span' });
// Этот шаблон определяет тег для всех блоков `link`.
// Режим `tag` может быть переопределён по произвольному условию.

block('link').match((node, ctx) => ctx.url)({ tag: 'a' });
// Этот шаблон определяет тег `a` только в случае, если в блоке `link` есть поле `url`.
// Иначе тег будет `span`, как определено в предыдущем шаблоне.
```

### Соответствие шаблону (pattern matching)

Для каждого узла входного дерева данных шаблонизатор проверяет условие на
соответствие шаблону.

```js
block('list')({ tag: 'ul' });
block('item')({ tag: 'li' });
```

Для каждого блока `list` будет применён шаблон с тегом `ul`. Для каждого блока
`item` — шаблон с тегом `li`.

Например, для входных данных:
```js
{
  block: 'list',
  content: [
    {
      block: 'item',
      content: {
          block: 'list',
          content: [
              { block: 'item', content: 'CSS' },
              { block: 'item', content: 'HTML' }
          ]
      }
    },
    {
      block: 'item',
      content: {
          block: 'list',
          content: [
              { block: 'item', content: 'JS' }
          ]
      }
    }
  ]
}
```

*Результат шаблонизации:*

```html
<ul class="list">
    <li class="item">
        <ul class="list">
            <li class="item">CSS</li>
            <li class="item">HTML</li>
        </ul>
    </li>
    <li class="item">
        <ul class="list">
            <li class="item">JS</li>
        </ul>
    </li>
</ul>
```

Использовать декларативные шаблоны так же просто, как CSS для HTML.

### Автоматический обход входных данных

По предыдущему примеру вы могли заметить, что bem-xjst автоматически обходит
входные данные заглядывая в поле `content`.

### Рендеринг по умолчанию

Встроенное поведение позволяет вам рендерить данные без шаблонов. Для данных из
примера выше вы получите вот такой результат по умолчанию:

```html
<div class="list">
    <div class="item">
        <div class="list">
            <div class="item">CSS</div>
            <div class="item">HTML</div>
        </div>
    </div>
    <div class="item">
        <div class="list">
            <div class="item">JS</div>
        </div>
    </div>
</div>
```

Как видите, большую часть работы шаблонизатор сделал за вас. Осталось только
добавить несколько шаблонов для тегов и ваш HTML будет выглядеть вполне
прилично.

### Чистый JS

Шаблонизатор и сами шаблоны используют чистый JavaScript, что позволяет вам
использовать всю мощь JS-инфраструктуры: автоматические
валидаторы кода и инструменты вроде JSHint/ESLint.

### Работает на клиенте и сервере

`bem-xjst` можно использовать в браузере и в средах выполнения JavaScript, включая Node.js.

## Подробности

Читайте документацию:

1. [О bem-xjst](/docs/ru/1-about.md)
2. [Быстрый старт](/docs/ru/2-quick-start.md)
3. [API: использование, сигнатура и описание методов](/docs/ru/3-api.md)
4. [Формат входных данных](/docs/ru/4-data.md): BEMJSON
5. [Шаблоны: синтаксис](/docs/ru/5-templates-syntax.md)
6. [Шаблоны: контекст](/docs/ru/6-templates-context.md)
7. [Runtime](/docs/ru/7-runtime.md): как выбираются и применяются шаблоны

## Попробуйте

### Online-песочница

[Online demo](https://bem.github.io/bem-xjst/) позволяет вам делиться ссылкой на
примеры шаблонов и входных данных.

### Установка из GitHub

Вам потребуется [Node.js](https://nodejs.org/) v0.10 или старше и [npm](https://www.npmjs.com/).

Установите пакет напрямую из GitHub:

```bash
npm install github:rails-architect/bem-xjst
```

Чтобы установка была привязана к конкретной ветке или тегу, укажите его после `#`:

```bash
npm install github:rails-architect/bem-xjst#master
```

Скопируйте [пример из документации](https://github.com/rails-architect/bem-xjst/blob/master/docs/ru/2-quick-start.md#Простой-пример) или смотрите [простой пример](https://github.com/rails-architect/bem-xjst/tree/master/examples/simple-page) в репозитории. Затем прочитайте [документацию](https://github.com/rails-architect/bem-xjst/blob/master/docs/ru/) и начинайте экспериментировать с шаблонизатором.

## bem-xjst используется в продакшене?

Да. Проекты компаний [Яндекс](https://company.yandex.ru/) и Альфа-Банк, а также проекты с открытым исходным кодом основанные на [bem-core](https://github.com/bem/bem-core) и [bem-components](https://github.com/bem/bem-components), которые тоже используют bem-xjst.

Это утверждение относится к исходному проекту [`bem/bem-xjst`](https://github.com/bem/bem-xjst) и не означает, что данный форк используется перечисленными организациями.

## Тест на производительность

См. [readme](https://github.com/rails-architect/bem-xjst/tree/master/bench).

## Runtime линтер

См. [readme](https://github.com/rails-architect/bem-xjst/tree/master/runtime-lint).

## Статический линтер и автоматическая миграция шаблонов

См. [readme](https://github.com/rails-architect/bem-xjst/tree/master/migration).

## Ссылки

* [Документация на bem.info](https://ru.bem.info/platform/bem-xjst/)
* [Changelog](CHANGELOG.md) и [описание релизов](https://github.com/rails-architect/bem-xjst/releases)
* [Гайд для контрибьюторов](https://github.com/rails-architect/bem-xjst/blob/master/CONTRIBUTING.md)
* [Онлайн демо](https://bem.github.io/bem-xjst/) (you can share code snippets)
* Twitter аккаунт: [@bemxjst](https://twitter.com/bemxjst)
* [Гайд по миграции](https://github.com/rails-architect/bem-xjst/wiki/Migration-guides) для всех мажорных версий
