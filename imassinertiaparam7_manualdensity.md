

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IMassInertiaParam7 ](imassinertiaparam7.md) > [IMassInertiaParam7 - свойства ](imassinertiaparam7_props.md) ManualDensity - Ручное задание плотности | Scroll [ [ [ ](imassinertiaparam7_manualmass.md "К следующему разделу")](imassinertiaparam7_props.md "На уровень выше")](imassinertiaparam7_lyz.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imassinertiaparam7.md)

Тип данных: double

Синтаксис Automation:

| iObject.ManualDensity = ManualDensity | Установить свойство ([* ](1.md)) |
| --- | --- |
| iObject.SetManualDensity( ManualDensity) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->put_ManualDensity( ManualDensity ) | Устанoовить свойство |
| --- | --- |
  
Примечание:

1\. Свойство доступно только для записи. Позволяет явно установить значение плотности. Введенное значение появится в поле Плотность.

2\. Единицы измерения плотности определяются значениями свойств [IMassInertiaParam7::MassUnits](imassinertiaparam7_massunits.md) и [IMassInertiaParam7::LengthUnits](imassinertiaparam7_lengthunits.md).

3\. Для задания плотности необходимо выполнить следующие действия:

•установить режим Расчет параметров плотности (см. свойство [IMassInertiaParam7::MassSettingMode](imassinertiaparam7_masssettingmode.md)).

•установить режим Ручной ввод плотности (см. свойство [IMassInertiaParam7::DensityMode](imassinertiaparam7_densitymode.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |