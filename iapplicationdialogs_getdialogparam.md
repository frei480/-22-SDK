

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IApplicationDialogs ](iapplicationdialogs.md) > [IApplicationDialogs - методы ](iapplicationdialogs_methods.md) GetDialogParam - Получить интерфейс параметров для вызова диалога | Scroll [ [ [ ](iapplicationdialogs_selectthread.md "К следующему разделу")](iapplicationdialogs_methods.md "На уровень выше")](iapplicationdialogs_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplicationdialogs.md)

Синтаксис Automation:

LPDISPATCH GetDialogParam( KompasAPIObjectTypeEnum ParamType );

Синтаксис COM:

HRESULT GetDialogParam( KompasAPIObjectTypeEnum ParamType, IKompasAPIObject * * Result );

Возвращаемое значение:

|  | \- интерфейс параметров диалога в зависимости от параметра ParamType. |
| --- | --- |
  
Входные параметры:

| ParamType | \- тип параметров диалога. |
| --- | --- |
| ksObjectThreadDialogParam | \- параметры диалога Выбор стандарта резьбы [IThreadDialogParam](ithreaddialogparam.md) для функции [IApplicationDialogs::SelectThread](iapplicationdialogs_selectthread.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |