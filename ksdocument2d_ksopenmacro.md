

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Составные объекты ](bt1730612.md) ksOpenMacro - Открыть макроэлемент для редактирования | Scroll [ [ [ ](ksdocument2d_ksgetmacroparam.md "К следующему разделу")](bt1730612.md "На уровень выше")](ksdocument2d_ksmacro.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksOpenMacro](ksopenmacro.md).

Синтаксис Automation:

long ksOpenMacro (long macro);

Входной параметр:

| macro | \- указатель на макроэлемент. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Когда макроэлемент открыт для редактирования; можно добавлять в его состав новые объекты вида, использовать метод [ksDocument2D::ksFindObj](ksdocument2d_ksfindobj.md).

Режим редактирования закрывается методом [ksDocument2D::ksEndObj](ksdocument2d_ksendobj.md);

В режиме редактирования открыт доступ к внутренним объектам макроэлементов. Теперь при создании макроэлемента или при добавлении к макроэлементу новых объектов вида выдается указатель на внутренние объекты, как и на самостоятельные объекты вида.

Допускается вводить пустой макроэлемент. Пустой макроэлемент является вырожденным объектом. Он существует только в период редактирования документа. После записи документа, в котором находился пустой макроэлемент, этот макроэлемент будет удален. Макроэлемент считается нормальным, если в нем находится хотя бы один внутренний объект.

Все методы работы с указателями на объекты допускают работу с внутренними объектами макроэлемента. Это методы:

[ksDocument2D::ksDeleteObj](ksdocument2d_ksdeleteobj.md)

[ksDocument2D::ksMoveObj](ksdocument2d_ksmoveobj.md)

[ksDocument2D::ksLightObj](ksdocument2d_kslightobj.md)

[ksDocument2D::ksTransformObj](ksdocument2d_kstransformobj.md)

[ksDocument2D::ksGetObjParam](ksdocument2d_ksgetobjparam.md)

[ksDocument2D::ksSetObjParam](ksdocument2d_kssetobjparam.md)

[ksDocument2D::ksRotateObj](ksdocument2d_ksrotateobj.md)

[ksDocument2D::ksCopyObj](ksdocument2d_kscopyobj.md)

[ksDocument2D::ksSymmetryObj](ksdocument2d_kssymmetryobj.md)

[ksDocument2D::ksEditViewObject](ksdocument2d_kseditviewobject.md)

[ksDocument2D::ksGetObjGabaritRect](ksdocument2d_ksgetobjgabaritrect.md)

[ksDocument2D::ksDecomposeObj](ksdocument2d_ksdecomposeobj.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |