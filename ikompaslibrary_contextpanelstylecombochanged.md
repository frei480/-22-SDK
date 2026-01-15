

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


| [Создание прикладных библиотек ](libraries_create.md) > [Оформление прикладных библиотек типа ActiveX ](cr119224.md) > [Интерфейс IKompasLibrary ](ikompaslibrary.md) > [IKompasLibrary- методы ](ikompaslibrary_methods.md) ContextPanelStyleComboChanged - Изменение значения в стилевом комбобоксе всплывающей панели | Scroll [ [ [ ](ikompaslibrary_createmacrofromsample.md "К следующему разделу")](ikompaslibrary_methods.md "На уровень выше")](ikompaslibrary_beginunloadlibrary.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompaslibrary.md)

Синтаксис:

HRESULT ContextPanelStyleComboChanged( BSTR StyleComboID, long styleType, long newValue, VARIANT_BOOL * Result );

Входные параметры:

| StyleComboID | \- cтроковый идентификатор стилевого комбобокса описанного в манифесте библиотеки, |
| --- | --- |
| styleType | \- тип стилевого комбобокса из перечисления [ControlTypeEnum](controltypeenum.md). |
  
Возвращаемое значение:

Не используется

Примечание:

Функция вызывается, если приложение подтвердило, что поддерживает работу данного метода (см. [IKompasLibrary::IsFunctionEnable](ikompaslibrary_isfunctionenable.md)).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |