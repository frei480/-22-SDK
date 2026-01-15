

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) Функции работы с макроэлементами и библиотечными макроэлементами | Scroll [ [ [ ](editmacromode.md "К следующему разделу")](cm1919792.md "На уровень выше")](cm1919792.md "К предыдущему разделу") |
| --- | --- |
  
Библиотечный макроэлемент - это макроэлемент, имеющий пользовательские параметры.

Пользовательские параметры могут быть записаны в макроэлемент при помощи функции [ksSetMacroParam](kssetmacroparam.md).

Также при помощи функции ksSetMacroParam может быть включен режим управления характерными точками макроэлемента (поддержка макроэлементом интерфейса [ILibHPObject](ilibhpobject.md) ), отработка событий внешних воздействий на макроэлемент (поддержка макроэлементом интерфейса [ILibExternalObject](ilibexternalobject.md)), выключен\включен режим редактирования макроэлемента по двойному щелчку мыши.

Получить пользовательские параметры можно при помощи функции [GetMacroParam](getmacroparam.md).

Подразделы:

[EditMacroMode - Получить режим работы функции библиотеки (создание нового или редактирование существующего макроэлемента) ](editmacromode.md)

[GetMacroParam - Получить параметры макроэлемента ](getmacroparam.md)

[GetMacroParamSize - Получить размер памяти параметров указанного макроэлемента ](getmacroparamsize.md)

[GetMacroPlacement - Получить точку привязки и угол поворота макроэлемента ](getmacroplacement.md)

[ksAddObjectToMacro - Добавить объект, слой, вид или группу объектов в макроэлемент ](ksaddobjecttomacro.md)

[ksGetMacroEditParam - Получить параметры редактирования указанного макроэлемента ](ksgetmacroeditparam.md)

[ksGetMacroEditParamW - Получить параметры редактирования указанного макроэлемента (Unicode) ](ksgetmacroeditparamw.md)

[ksGetMacroPlacement - Получить точку привязки и угол поворота макроэлемента ](ksgetmacroplacement.md)

[ksGetMacroPlacementEx - Получить точку привязки и угол поворота макроэлемента ](ksgetmacroplacementex.md)

[ksGetMacroWaitDblClickEdit - Получить режим ожидания DblClick при редактировании макроэлемента ](ksgetmacrowaitdblclickedit.md)

[ksOpenMacro - Открыть макроэлемент для редактирования ](ksopenmacro.md)

[ksSetMacroParam - Записать параметры макроэлемента ](kssetmacroparam.md)

[ksSetMacroParamW - Записать параметры макроэлемента (Unicode) ](kssetmacroparamw.md)

[ksSetMacroPlacementEx - Установить точку привязки и угол поворота макроэлемента ](kssetmacroplacementex.md)

[ksSetMacroWaitDblClickEdit - Изменить режим ожидания DblClick при редактировании макроэлемента ](kssetmacrowaitdblclickedit.md)

[ksUpdateMacro - Очистить макроэлемент и положить в него группу ](ksupdatemacro.md)

[Macro - Создать новый макроэлемент ](macro.md)

[SetMacroParam - Установить параметры макроэлемента ](setmacroparam.md)

[SetMacroPlacement - Установить точку привязки и угол поворота макроэлемента ](setmacroplacement.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |