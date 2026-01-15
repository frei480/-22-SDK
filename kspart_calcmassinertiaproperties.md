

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


| [API интерфейсов. Версия 5](ag57940.md) > [Документ - модель (Интерфейсы - ksDocument3D, IDocument3D ) ](ksdocument3d.md) > [Компонент сборки (деталь или подсборка). Интерфейсы ksPart и IPart ](kspart.md) > [IPart - методы ](kspart_methods.md) CalcMassInertiaProperties - Определить массово-центровочные характеристики | Scroll [ [ [ ](kspart_getmateconstraintobjects.md "К следующему разделу")](kspart_methods.md "На уровень выше")](kspart_getmass.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](kspart.md)

Синтаксис Automation:

LPDISPATCH CalcMassInertiaProperties (long bitVector);

Синтаксис COM:

LPMASSINERTIAPARAM CalcMassInertiaProperties (unsigned int bitVector);

Входной параметр:

| bitVector | \- определяет размерность длины, размерность массы. |
| --- | --- |
  
Возвращаемое значение:

|  | указатель на интерфейс [ksMassInertiaParam](ksmassinertiaparam.md) или [IMassInertiaParam](ksmassinertiaparam.md). |
| --- | --- |
  
Примечание:

Варианты значений для задания значений bitVector находятся в интервале [ST_MIX_MM..ST_MIX_KG]

Пример:

(метры|кг - ST_MIX_M|ST_MIX_KG)

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |