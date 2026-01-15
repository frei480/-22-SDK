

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа со слоями ](cm1740643.md) > [Функции работы со слоями ](layers_fncts_common.md) Layer - Сделать слой текущим | Scroll [ [ [ ](cm1826821.md "К следующему разделу")](layers_fncts_common.md "На уровень выше")](getlayerreference.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](layer_getlayerreference_getlayernumber_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksLayer](ksdocument2d_kslayer.md).

Синтаксис:

reference Layer (int n);

Входной параметр:

| n | \- номер слоя. |
| --- | --- |
  
Возвращаемое значение:

| указатель на слой | \- в случае удачного завершения, |
| --- | --- |
| 0 | \- в случае неудачи. |
  
Примечание:

Если слоя с заданным номером нет, он создается.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |