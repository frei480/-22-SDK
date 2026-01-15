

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Создание графических объектов ](cm1732355.md) > [Работа с макроэлементами и библиотечными макроэлементами ](cm1919792.md) > [Функции работы с макроэлементами и библиотечными макроэлементами ](lib_macro_object_def.md) ksGetMacroPlacement - Получить точку привязки и угол поворота макроэлемента | Scroll [ [ [ ](ksgetmacroplacementex.md "К следующему разделу")](lib_macro_object_def.md "На уровень выше")](ksgetmacroeditparamw.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetMacroPlacement](ksdocument2d_ksgetmacroplacement.md).

Синтаксис:

int ksGetMacroPlacement (reference macro,

double *x,

double *y,

double *angl);

unsigned char sheetParam);

Входные параметры:

| macro | \- указатель на макроэлемент (0 - редактируемый макроэлемент), |
| --- | --- |
| sheetParam | \- признак системы координат: 1 - координаты и угол заданы в СК макроэлемента, 0 - в СК вида. |
  
Выходные параметры:

| x, y | \- координаты точки привязки макроэлемента, |
| --- | --- |
| angl | \- угол поворота макроэлемента от оси OX против часовой стрелки (в градусах). |
  
Возвращаемое значение:

| 1 | \- в случае успеха, |
| --- | --- |
| 0 | \- в случае неудачи, |
| -1 | \- если у макроэлемента нет СК (не вызывалась функция [SetMacroPlacement](setmacroplacement.md)), |
  
Смотрите также:

Функция [SetMacroPlacement.](setmacroplacement.md)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |