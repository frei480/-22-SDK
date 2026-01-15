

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Поиск объектов ](bb2838772.md) > [Интерфейс IFindObjectParameters ](ifindobjectparameters.md) > [IFindObjectParameters - свойства ](ifindobjectparameters_propers.md) DisabledViews - Игнорируемые виды | Scroll [ [ [ ](ifindobjectparameters_drawingobjecttype.md "К следующему разделу")](ifindobjectparameters_propers.md "На уровень выше")](ifindobjectparameters_disabledobjects.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ifindobjectparameters.md)

Тип данных: VARIANT

Синтаксис Automation:

| DisabledViews = Object.DisabledViews | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.DisabledViews = DisabledViews | Установить свойство ([**](2.md)) |
| DisabledViews = Object.GetDisabledViews() | Получить свойство ([**](2.md)) |
| Object.SetDisabledViews( DisabledViews ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_DisabledViews( &DisabledViews ) | Получить свойство |
| --- | --- |
| Object.put_DisabledViews( DisabledViews ) | Установить свойство |
  
Примечание.

1\. Позволяет получать и устанавливать вид или список видов, игнорируемые при поиске.

2\. Массив возвращается в виде массива SAFEARRAY видов LPDISPATCH (VT_ARRAY | VT_DISPATCH).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |