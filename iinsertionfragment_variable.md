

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Вставки видов, фрагментов, OLE объектов ](bb2331024.md) > [Интерфейс IInsertionObject ](iinsertionobject.md) > [Интерфейс IInsertionFragment ](iinsertionfragment.md) > [IInsertionFragment - свойства ](iinsertionfragment_props.md) Variable - Получить параметрическую переменную по имени, индексу или указателю на размер | Scroll [ [ [ ](iinsertionfragment_variables.md "К следующему разделу")](iinsertionfragment_props.md "На уровень выше")](iinsertionfragment_scale.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iinsertionfragment.md)

Тип данных: указатель на интерфейс параметрической переменной [IVariable7](ivariable7.md)

Синтаксис Automation:

| Variable = Object.Variable ( VARIANT Index ) | Получить свойство ([* ](1.md)) |
| --- | --- |
| Variable = Object.GetVariable( VARIANT Index ) | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_Variable( VARIANT Index, &Variable ) | Получить свойство |
| --- | --- |
  
Входные параметры:

| Index | \- индекс, имя или указатель на размер параметрической переменной. |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получать интерфейс параметрической переменной.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |