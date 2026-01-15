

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Размеры и технологические обозначения ](cm1742473.md) > [Функции построения размеров /обозначений ](dims_signs_fncts_common.md) OpenTechnicalDemand - Открыть технические требования | Scroll [ [ [ ](positionleader.md "К следующему разделу")](dims_signs_fncts_common.md "На уровень выше")](markerleader.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](open_close_technicaldemand_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksOpenTechnicalDemand](ksdocument2d_ksopentechnicaldemand.md)

Синтаксис:

int OpenTechnicalDemand (reference pGab);

Входные параметры:

| pGab | \- указатель на динамический массив параметров листов технических требований типа RECT_ARR. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- в случае успешного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Следующие далее функции до вызова [CloseTechnicalDemand](closetechnicaldemand.md) определяют текст технических требований. Параметр pGab определяет массив габаритных прямоугольников страниц технических требований неопределенной длины. Если pGab = 0, то технические требования размещаются на одной странице автоматически.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |