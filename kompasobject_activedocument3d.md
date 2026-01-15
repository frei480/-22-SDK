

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ActiveDocument3D - Получить указатель на интерфейс текущего документа трехмерной модели | Scroll [ [ [ ](kompasobject_activedocument2d.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kompasobject.md)

Аналог данного метода при использовании API экспортных функций - [ksGetActive3dDocument](ksgetactive3ddocument.md).

Синтаксис Automation:

LPDISPATCH ActiveDocument3D();

Возвращаемое значение:

|  | \- указатель на интерфейс документа трехмерной модели [ksDocument3D](ksdocument3d.md). |
| --- | --- |
  
Синтаксис COM:

Чтобы получить интерфейс текущего документа трехмерной модели при программировании на COM, нужно использовать экспортную функцию LPDOCUMENT3D ksGetActive3dDocument();

Возвращаемое значение:

|  | \- указатель на интерфейс документа трехмерной модели [IDocument3D](ksdocument3d.md). |
| --- | --- |
  
Примечание:

Если документ трехмерной модели не активен, функция возвращает NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |