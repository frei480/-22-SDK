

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Функции работы с макроэлементами и библиотечными макроэлементами ](lib_macro_object_def.md) SetMacroPlacement - Установить точку привязки и угол поворота макроэлемента | Scroll [ [ [ ](cm1819576.md "К следующему разделу")](lib_macro_object_def.md "На уровень выше")](setmacroparam.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetMacroPlacement](ksdocument2d_kssetmacroplacement.md).

Синтаксис:

int SetMacroPlacement(reference macro,

double x,

double y,

double angl,

int relativ);

Входные параметры:

| macro | \- указатель на макроэлемент (0 - редактируемый макроэлемент), |
| --- | --- |
| x, y | \- координаты точки привязки макроэлемента, |
| angl | \- угол поворота макроэлемента от оси OX против часовой стрелки (в градусах), |
| relativ | \- признак системы координат: 1 - координаты и угол заданы в СК макроэлемента, 0 - в СК вида. |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Смотрите также:

– Функции [GetMacroPlacement](getmacroplacement.md), [ksGetMacroPlacement](ksgetmacroplacement.md), [ksSetMacroPlacementEx](kssetmacroplacementex.md)

– [Рекомендации](mirrored_macro.md) по обеспечению корректного редактирования библиотекой макроэлементов, геометрия которых зеркально отражена, относительно исходного ее построения.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |