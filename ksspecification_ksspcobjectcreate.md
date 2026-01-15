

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Интерфейсы спецификации ksSpecification, ISpecification ](cb1747230.md) > [Интерфейс спецификации ksSpecification ](ksspecification.md) > [ksSpecification - методы ](ksspecification_methods.md) ksSpcObjectCreate - Создать объект спецификации в графическом документе | Scroll [ [ [ ](ksspecification_ksspcobjectedit.md "К следующему разделу")](ksspecification_methods.md "На уровень выше")](ksspecification_ksspcmassa.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksspecification.md)

Аналог данного метода при использовании API экспортных функций - [ksSpcObjectCreate](ksspcobjectcreate.md).

Синтаксис Automation:

long ksSpcObjectCreate (BSTR nameLib,

long styleNumb,

long secNumb,

long subSecNumb,

double numb,

short typeObj);

Входные параметры:

| nameLib | \- имя библиотеки стилей спецификации, |
| --- | --- |
| styleNumb | \- номер стиля спецификации в библиотеке, |
| secNumb | \- номер раздела, |
| subSecNumb | \- номер подраздела, |
| numb | \- для базового объекта - тип атрибута, который задан по ключам, или 0, для вспомогательного объекта - номер базового объекта, к которому прикрепляется вспомогательный, либо 0, |
| typeObj | \- тип строки спецификации (0- базовый объект, 1 – вспомогательный объект). |
  
Возвращаемое значение:

| 1 | \- в случае удачного завершения. |
| --- | --- |
  
Примечания:

1\. Объект спецификации - составной объект. Его создание завершается методом [ksSpecification::ksSpcObjectEnd](ksspecification_ksspcobjectend.md).

2\. Для атрибутов, описанных по ключам, нужно указать тип в numb, потому что типов с одинаковыми ключами может быть несколько.

3\. Параметры nameLib и styleNumb используются только для объектов спецификации в графическом документе.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |