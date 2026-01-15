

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


| [API интерфейсов. Версия 7](applicate.md) > [Приложение ](ap1782828.md) > [Параметры процесса ](ap1803662.md) > [Интерфейс IContentDialogParam ](icontentdialogparam.md) > [IContentDialogParam - методы ](icontentdialogparam_methods.md) AddLeftToolButton - Добавить кнопку в левую панель | Scroll [ [ [ ](icontentdialogparam_addrighttoolbutton.md "К следующему разделу")](icontentdialogparam_methods.md "На уровень выше")](icontentdialogparam_methods.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](icontentdialogparam.md)

Синтаксис Automation:

BOOL AddLeftToolButton( BSTR Header, BOOL HeaderVisible, long CommandID, long IconId, BSTR IconFont, ButtonTypeEnum ButtonType );

Синтаксис COM:

HRESULT AddLeftToolButton( BSTR Header, BOOL HeaderVisible, long CommandID, long IconId, BSTR IconFont, ButtonTypeEnum ButtonType, BOOL * Result );

Возвращаемое значение:

| TRUE | \- в случае успешного завершения. |
| --- | --- |
  
Входные параметры:

| Header | \- имя кнопки, |
| --- | --- |
| HeaderVisible | \- отображать имя кнопки на панели, |
| CommandID | \- идентификатор команды, |
| IconId | \- идентификатор иконки из шрифта, |
| IconFont | \- имя шрифта, |
| ButtonType | \- тип кнопки из перечисления [ButtonTypeEnum](buttontypeenum.md). |
  
Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |