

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ 3D ](bc1473974.md) > [Компоненты ](bc2609111.md) > [Интерфейс IMassInertiaParam7 ](imassinertiaparam7.md) > [IMassInertiaParam7 - методы ](imassinertiaparam7_methods.md) SetMaterial - Установить материал и плотность | Scroll [ [ [ ](isourcepart7params.md "К следующему разделу")](imassinertiaparam7_methods.md "На уровень выше")](imassinertiaparam7_getaxisz.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](imassinertiaparam7.md)

Синтаксис Automation:

BOOL SetMaterial( BSTR Name,

double density );

Синтаксис COM:

HRESULT SetMaterial( BSTR Name,

double Density,

BOOL * PVal);

Входные параметры:

| Name | \- наименование материала, |
| --- | --- |
| Density | \- плотность материала (г/куб.мм). |
  
Возвращаемое значение:

| TRUE | \- в случае успешного завершения, |
| --- | --- |
| FALSE | \- в случае неудачи. |
  
Примечание:

Метод позволяет рассчитать массово-центровочные характеристики объекта. Метод следует вызывать после изменения одного из параметров объекта, чтобы привести остальные параметры в соответствие с измененным.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |