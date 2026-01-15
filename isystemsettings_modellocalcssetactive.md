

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


| [API интерфейсов. Версия 7](applicate.md) > [Работа с настройками ](adjstment.md) > [Интерфейс ISystemSettings ](isystemsettings.md) > [ISystemSettings - свойства ](isystemsettings_props.md) ModelLocalCSSetActive - При создании ЛСК назначать ее текущей СК | Scroll [ [ [ ](isystemsettings_modelsmoothmotion.md "К следующему разделу")](isystemsettings_props.md "На уровень выше")](isystemsettings_modellocalcscreateinabsolutecs.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](isystemsettings.md)

Тип данных: BOOL

Значение свойства:

| TRUE | \- новая локальная система координат станет текущей, |
| --- | --- |
| FALSE | \- текущей останется старая СК. |
  
Синтаксис Automation:

| ModelLocalCSSetActive = iObject.ModelLocalCSSetActive | Получить свойство ([* ](1.md)) |
| --- | --- |
| iObject.ModelLocalCSSetActive = ModelLocalCSSetActive | Установить свойство ([* ](1.md)) |
| ModelLocalCSSetActive = iObject.GetModelLocalCSSetActive() | Получить свойство ([**](2.md)) |
| iObject.SetModelLocalCSSetActive(ModelLocalCSSetActive) | Установить свойство ([**](2.md)) |
  
Синтаксис COM:

| iObject->get_ModelLocalCSSetActive (&ModelLocalCSSetActive) | Получить свойство, |
| --- | --- |
| iObject->put_ModelLocalCSSetActive (&ModelLocalCSSetActive) | Установить свойство. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |