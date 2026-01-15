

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [Объект Дерева построения (Интерфейсы ksFeature, IFeature) ](ksfeature.md) > [Измерение расстояния и угла между двумя примитивами (Интерфейсы ksMeasurer, IMeasurer) ](ksmeasurer.md) > [IMeasurer - методы ](ksmeasurer_methods.md) NormalDistance - Получить расстояние по нормали (межосевое или расстояние между гранями) | Scroll [ [ [ ](ksmeasurer_setobject1.md "К следующему разделу")](ksmeasurer_methods.md "На уровень выше")](ksmeasurer_measureresult.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс..](ksmeasurer.md)

Синтаксис Automation:

double NormalDistance();

Синтаксис COM:

double NormalDistance();

Возвращаемое значение:

\- Максимальное расстояние по нормали между объектами (двумя гранями, гранью и ребром и т. п.).  
---  
  
Примечание:

Метод доступен после вызова метода [ksMeasurer::Calc](ksmeasurer_calc.md) (Automation) или [IMeasurer::Calc](ksmeasurer_calc.md) (COM).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |