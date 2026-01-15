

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) Расчет координат точек при S- образном соединении прямолинейных ребер (Интерфейс ISTrackingPointsMeasurer) | Scroll [ [ [ ](istrackingpointsmeasurer_methods.md "К следующему разделу")](ksfeature.md "На уровень выше")](ksmeasurer_setobject2.md "К предыдущему разделу") |
| --- | --- |
  
COM интерфейс для расчета координат точек при S- образном соединении прямолинейных ребер.

| ISTrackingPointsMeasurer | \- интерфейс COM |
| --- | --- |
  
Примечание:

1\. Интерфейс для расчета координат точки начала скругления сегмента ломаной при изменении величины радиуса, образующего скругление.

2\. Данный интерфейс может быть получен с использованием метода интерфейса [IPart::GetMathematic3D](ipart_getmathematic3d.md) с параметром type = o3d_sTrackingPointsMeasurer.

Подразделы:

[ISTrackingPointsMeasurer - методы ](istrackingpointsmeasurer_methods.md)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |