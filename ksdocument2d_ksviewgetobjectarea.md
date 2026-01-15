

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Группы объектов ](bt1732733.md) ksViewGetObjectArea - Получить группу графических объектов, определяющих область выделения, используя визуальный процесс | Scroll [ [ [ ](bt1734633.md "К следующему разделу")](bt1732733.md "На уровень выше")](ksdocument2d_ksstoretmpgroup.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksViewGetObjectArea](ksviewgetobjectarea.md).

Синтаксис Automation:

long ksViewGetObjectArea();

Возвращаемое значение:

| указатель на временную группу | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Так как сиcтема может работать только с одним процессом, то нужно завершить другие процессные функции: [ksDocument2D::ksCursor](ksdocument2d_kscursor.md), [ksDocument2D::ksPlacement](ksdocument2d_ksplacement.md), [ksDocument2D::ksCommandWindow](ksdocument2d_kscommandwindow.md), [ksDocument2D::ksEditViewObject](ksdocument2d_kseditviewobject.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |