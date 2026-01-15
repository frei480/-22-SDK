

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Вектор ](bc2295802.md) > [Интерфейс IVector3DByCoefficientsParameters ](ivector3dbycoefficientsparameters.md) > [IVector3DByCoefficientsParameters - свойства ](ivector3dbycoefficientsparameters_props.md) LocalCS - Локальная система координат | Scroll [ [ [ ](ivector3dbycurveparameters.md "К следующему разделу")](ivector3dbycoefficientsparameters_props.md "На уровень выше")](ivector3dbycoefficientsparameters_coefficientbyz.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ivector3dbycoefficientsparameters.md)

Тип данных: указатель на интерфейс [ILocalCoordinateSystem](ilocalcoordinatesystem.md)

Синтаксис Automation:

| LocalCS = Object.LocalCS | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.LocalCS = LocalCS | Установить свойство ([* ](1.md)) |
| LocalCS = Object.GetLocalCS() | Получить свойство ([**](2.md)) |
| Object.SetLocalCS( LocalCS ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_LocalCS( &LocalCS ) | Получить свойство |
| --- | --- |
| Object.put_LocalCS( LocalCS ) | Установить свойство |
  
Свойство позволяет устанавливать и получать локальную систему координат.

Примечание:

Чтобы установить глобальную СК, нужно передать NULL.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |