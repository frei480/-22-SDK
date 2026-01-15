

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Работа со слоями ](cm1740643.md) > [Функции работы со слоями ](layers_fncts_common.md) GetLayerNumber - Получить номер слоя | Scroll [ [ [ ](getlayerreference.md "К следующему разделу")](layers_fncts_common.md "На уровень выше")](changeobjectlayer.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](layer_getlayerreference_getlayernumber_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetLayerNumber](ksdocument2d_ksgetlayernumber.md).

Синтаксис:

int GetLayerNumber (reference p);

Входной параметр:

| p | \- указатель на слой. |
| --- | --- |
  
Возвращаемое значение:

| номер слоя | \- в случае удачного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечания:

1\. Системный слой имеет номер 0.

2\. Если p - объект слоя, возвращается номер слоя этого объекта.

3\. Если p = 0, то возвращается номер текущего слоя.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |