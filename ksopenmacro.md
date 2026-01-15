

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Функции работы с макроэлементами и библиотечными макроэлементами ](lib_macro_object_def.md) ksOpenMacro - Открыть макроэлемент для редактирования | Scroll [ [ [ ](kssetmacroparam.md "К следующему разделу")](lib_macro_object_def.md "На уровень выше")](ksgetmacrowaitdblclickedit.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](ksopenmacro_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksOpenMacro](ksdocument2d_ksopenmacro.md).

Синтаксис:

int ksOpenMacro(reference macro);

Входной параметр:

| macro | \- указатель на макроэлемент. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

1\. После вызова функции можно добавлять в macro новые объекты вида, использовать функцию FindObj; режим закрывается функцией EndObj();

2\. Открыт доступ к внутренним объектам макроэлементов. Теперь при создании макроэлемента или при добавлении к макроэлементу новых объектов вида, на внутренние объекты выдается указатель (reference), как и на самостоятельные объекты вида.

[Пример...](ksopenmacro_example1.md).

3\. Допускается вводить пустой макроэлемент. Пустой макроэлемент является вырожденным объектом. Он живет только в период редактирования документа. После записи документа, в котором находился пустой макро, этот макро будет удален. Макроэлемент считается нормальным, если в нем находится хотя бы один внутренний объект.

[Пример…](ksopenmacro_example2.md)

4\. Функции работы с указателями на объекты допускают работу с внутренними объектами

макроэлемента. К ним относятся:

– [CopyObj](copyobj.md)

– [DecomposeObj](decomposeobj.md)

– [DeleteObj](deleteobj.md)

– [GetObjGabaritRect](getobjgabaritrect.md)

– [GetObjParam](getobjparam.md)

– [ksEditViewObject](kseditviewobject.md)

– [LightObj](lightobj.md)

– [MoveObj](moveobj.md)

– [RotateObj](rotateobj.md)

– [SetObjParam](setobjparam.md)

– [SymmetryObj](symmetryobj.md)

– [TransformObj](transformobj.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |