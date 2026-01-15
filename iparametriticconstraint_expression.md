

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Ограничения ](bb2391397.md) > [Интерфейс IParametriticConstraint ](iparametriticconstraint.md) > [IParametriticConstraint - свойства ](iparametriticconstraint_props.md) Expression - Выражение | Scroll [ [ [ ](iparametriticconstraint_index.md "К следующему разделу")](iparametriticconstraint_props.md "На уровень выше")](iparametriticconstraint_degrees.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iparametriticconstraint.md)

Тип данных: BSTR (строка)

Синтаксис Automation:

| Expression = iObject.Expression | Получить свойство([* ](1.md)) |
| --- | --- |
| iObject.Expression = Expression | Установить свойство ([* ](1.md)) |
| Expression = iObject.GetExpression() | Получить свойство ([**](2.md)) |
| iObject.SetExpression(Expression) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Expression = iObject->get_Expression() | Получить свойство |
| --- | --- |
| iObject->put_Expression(Expression) | Установить свойство |
  
Примечание:

1\. Свойство позволяет установить и получить выражение. Используется только для ограничения "Размер с переменной" (ksCDimWithVariable).

2\. Изменение параметра возможно на этапе создания ограничения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |