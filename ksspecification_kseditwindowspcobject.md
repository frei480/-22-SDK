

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksEditWindowSpcObject - Запустить окно редактирования для объекта спецификации, существующего в графическом документе | Scroll [ [ [ ](ksspecification_ksgetcurrentspcobject.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksdeletespcdescription.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksEditWindowSpcObject](kseditwindowspcobject.md).

Синтаксис Automation:

long ksEditWindowSpcObject (long obj);

Входной параметр:

| spcObj | \- указатель на объект спецификации. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечание:

Метод запускает процесс. Так как сиcтема может работать только с одним процессом, то нужно завершить другие "процессные" функции: [ksDocument2D::ksCursor](ksdocument2d_kscursor.md), [ksDocument2D::ksPlacement](ksdocument2d_ksplacement.md), [ksDocument2D::ksCommandWindow](ksdocument2d_kscommandwindow.md), [ksDocument2D::ksEditViewObject](ksdocument2d_kseditviewobject.md), [ksDocument2D::ksCreateViewObject](ksdocument2d_kscreateviewobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |