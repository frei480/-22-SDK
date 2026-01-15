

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IApplicationDialogs ](iapplicationdialogs.md) > [IApplicationDialogs - методы ](iapplicationdialogs_methods.md) SelectThread - Выбор стандарта резьбы | Scroll [ [ [ ](iapplicationdialogs_showcontentdialog.md "К следующему разделу")](iapplicationdialogs_methods.md "На уровень выше")](iapplicationdialogs_getdialogparam.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](iapplicationdialogs.md)

Синтаксис Automation:

BOOL SelectThread( OLE_HANDLE ParentHwnd, IThreadDialogParam * DialogParam );

Синтаксис COM:

HRESULT SelectThread( OLE_HANDLE ParentHwnd, IThreadDialogParam * DialogParam, BOOL * Result );

Возвращаемое значение:

| TRUE | \- если пользователь закрывает диалог с выбором значения, |
| --- | --- |
| FALSE | \- при отмене или ошибке. |
  
Входные параметры:

| TParentHwnd | \- дескриптор родительского окна, |
| --- | --- |
| DialogParam | \- параметры диалога. |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |