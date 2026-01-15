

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Работа со слоями ](bt1732273.md) ksGetLayerNumber - Получить номер слоя | Scroll [ [ [ ](ksdocument2d_ksgetlayerreference.md "К следующему разделу")](bt1732273.md "На уровень выше")](ksdocument2d_kschangeobjectlayer.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [GetLayerNumber](getlayernumber.md).

Синтаксис Automation:

long ksGetLayerNumber (long Reference);

Входной параметр:

| Reference | \- указатель на слой. |
| --- | --- |
  
Возвращаемое значение:

| номер слоя | \- в случае удачного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечания:

1\. Системный слой имеет номер 0.

2\. Если Reference - объект слоя, возвращается номер слоя этого объекта.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |