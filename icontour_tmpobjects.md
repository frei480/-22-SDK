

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 2D ](bb2325661.md) > [Геометрия ](bb2333035.md) > [Интерфейс IContour ](icontour.md) > [IContour - свойства ](icontour_props.md) TmpObjects - Временные объекты из сегментов в виде SAFEARRAY'я DISPATCH - VT_ARRAY | VT_DISPATCH | Scroll [ [ [ ](icontour_methods.md "К следующему разделу")](icontour_props.md "На уровень выше")](icontour_segment.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontour.md)

Тип данных: VARIANT

Значения свойства:

| Массив SafeArray типа VT_ARRAY | VT_DISPATCH. |  |
| --- | --- |
  
Синтаксис Automation:

| TmpObjects = iObject.TmpObjects; | Получить свойство([* ](1.md)) |
| --- | --- |
| TmpObjects = iObject.GetTmpObjects(); | Получить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_TmpObjects( &TmpObjects ) | Получить свойство |
| --- | --- |
  
Примечание:

1\. Свойство позволяет получить массив SAFEARRAY временных объектов, входящих в контур.

2\. Свойство доступно только для чтения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |