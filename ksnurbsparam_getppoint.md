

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [Интерфейсы параметров графических примитивов ](cd1743949.md) > [NURBS ](cd1751192.md) > [Кривая NURBS (Интерфейс ksNurbsParam) ](ksnurbsparam.md) > [ksNurbsParam - методы ](ksnurbsparam_methods.md) GetPPoint - Получить динамический массив точек сплайна типа NURBS_POINT_ARR | Scroll [ [ [ ](ksnurbsparam_init.md "К следующему разделу")](ksnurbsparam_methods.md "На уровень выше")](ksnurbsparam_getpknot.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksnurbsparam.md)

Синтаксис Automation:

LPDISPATCH GetPPoint();

Возвращаемое значение:

|  | \- указатель на интерфейс динамического массива [ksDynamicArray](ksdynamicarray.md) точек сплайна типа NURBS_POINT_ARR. |
| --- | --- |
  
Примечания:

Если для описания NURBS выбран вариант ALLPARAM или SHEET_ALLPARAM, то способ заполнения массива точек определяется значением параметра Close:

•Если Close=0 (NURBS замкнут) - параметры с разжатым узловым вектором,

•Если Close=1 (NURBS разомкнут) - параметры с зажатым узловым вектором.

Если для описания NURBS выбран вариант NURBS_CLAMPED_PARAM или NURBS_CLAMPED_SHEETPARAM, то, вне зависимости от значения параметра Close, возвращаются параметры с зажатым узловым вектором.

Смотрите также: [ksNurbsPointParam](ksnurbspointparam.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |