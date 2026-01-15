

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) ksCreateViewObject - Создать объект заданного типа, используя визуальный процесс создания объекта | Scroll [ [ [ ](ksdocument2d_kscursor.md "К следующему разделу")](ksdocument2d_methods.md "На уровень выше")](ksdocument2d_kscopyobjex.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksCreateViewObject](kscreateviewobject.md).

Синтаксис Automation:

long ksCreateViewObject (long type);

Входной параметр:

| type | \- тип объекта. |
| --- | --- |
  
[Типы объектов и интерфейсы...](objtypes.md)

Возвращаемое значение:

| указатель на созданный объект | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Метод распространяется на все объекты вида, кроме слоя, контура, нетипизированного макроэлемента, вставленного фрагмента и дуги эллипса.

Так как сиcтема может работать только с одним процессом, то нужно завершить другие "процессные" методы: [ksDocument2D::ksCursor](ksdocument2d_kscursor.md), [ksDocument2D::ksPlacement](ksdocument2d_ksplacement.md), [ksDocument2D::ksCommandWindow](ksdocument2d_kscommandwindow.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |