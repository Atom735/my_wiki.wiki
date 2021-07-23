# `Action`

[Flutter API](https://api.flutter.dev/flutter/widgets/Action-class.html)

abstract class [Action](#Action)\<T extends [Intent](#Intent)\> with [Diagnosticable](#Diagnosticable)


Базовый класс для действий.

Как следует из названия, [Action](#Action) - это действие или команда, которые необходимо выполнить. Обычно они вызываются в результате действия пользователя, такого как сочетание клавиш в виджете [Shortcuts](#Shortcuts), которое используется для поиска намерения, которое передается в [ActionDispatcher](#ActionDispatcher) для сопоставления намерения ([Intent](#Intent)) с действием ([Action](#Action)) и его вызова.

ActionDispatcher может ссылаться на [Action](#Action) на первичном фокусе, или без учета фокуса.

## <a name="Action.invoke"></a>invoke

Смотрите также:

- [Shortcuts](#Shortcuts) - это виджет, содержащий карту клавиш, в которой он ищет комбинации клавиш для вызова действий.
- [Actions](#Actions), который представляет собой виджет, который определяет карту намерения ([Intent](#Intent)) к действию ([Action](#Action)) и позволяет переопределить действия для его потомков.
- [ActionDispatcher](#ActionDispatcher), класс, который принимает действие ([Action](#Action)) и вызывает его, передавая заданное намерение ([Intent](#Intent)).

# `Intent`

[Flutter API](https://api.flutter.dev/flutter/widgets/Intent-class.html)

Абстрактный класс, представляющий конкретную конфигурацию Действия ([Action](#Action)).

Этот класс является тем, что карта [Shortcuts.shortcuts](#Shortcuts.shortcuts) имеет в качестве значений и используется [ActionDispatcher](#ActionDispatcher) для поиска действия и его вызова, предоставляя ему этот объект для извлечения информации о конфигурации.

Смотрите также:

- [Actions.invoke](#Actions.invoke), который вызывает действие, связанное с указанным [Intent](#Intent), с помощью виджета [Actions](#Actions), который наиболее плотно охватывает данный [BuildContext](#BuildContext).