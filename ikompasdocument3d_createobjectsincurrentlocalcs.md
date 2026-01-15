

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


| [API интерфейсов. Версия 7](applicate.md) > [Документ ](doc.md) > [Базовые интерфейсы ](ba1711015.md) > [Интерфейс IKompasDocument ](ikompasdocument.md) > [IKompasDocument - методы ](ikompasdocument_methods.md) > [Интерфейс IKompasDocument3D ](ikompasdocument3d.md) > [IKompasDocument3D - свойства ](ikompasdocument3d_props.md) CreateObjectsInCurrentLocalCS - Создавать новые объекты в текущей ЛСК | Scroll [ [ [ ](ikompasdocument3d_drawmode.md "К следующему разделу")](ikompasdocument3d_props.md "На уровень выше")](ikompasdocument3d_choosemanager.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ikompasdocument3d.md)

Тип данных: BOOL

Синтаксис Automation:

| CreateObjectsInCurrentLocalCS = Object.CreateObjectsInCurrentLocalCS | Получить свойство ([* ](1.md)) |
| --- | --- |
| Object.CreateObjectsInCurrentLocalCS = CreateObjectsInCurrentLocalCS | Установить свойство ([* ](1.md)) |
| CreateObjectsInCurrentLocalCS = Object.GetCreateObjectsInCurrentLocalCS() | Получить свойство ([**](2.md)) |
| Object.SetCreateObjectsInCurrentLocalCS( CreateObjectsInCurrentLocalCS ) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| Object.get_CreateObjectsInCurrentLocalCS( &CreateObjectsInCurrentLocalCS ) | Получить свойство |
| --- | --- |
| Object.put_CreateObjectsInCurrentLocalCS( CreateObjectsInCurrentLocalCS ) | Установить свойство |
  
Примечание:

Свойство позволяет включить режим создания объектов модели в текущей системе координат. Для правильной работы библиотек нужно включить режим, создать нужные объекты и выключить режим.

Если флаг включен, то 3D точка, ломаная, сплайн, эскиз, импортированная поверхность, операция без истории, деталь заготовка через API будут создаваться в текущей локальной системе координат.

Параметры создания в локальной системе координат зависят от настроек системы.

См. также: [ISystemSettings::ModelLocalCSCreateInAbsoluteCS](isystemsettings_modellocalcscreateinabsolutecs.md) и [ISystemSettings::ModelLocalCSSetActive](isystemsettings_modellocalcssetactive.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |