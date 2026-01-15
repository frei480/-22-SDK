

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


| [API интерфейсов. Версия 5](ag57940.md) > [KompasObject - Интерфейс API КОМПАС ](kompasobject.md) > [KompasObject - методы ](kompasobject_methods.md) ksModuleSpecification - Управление возможностью работы со спецификацией | Scroll [ [ [ ](kompasobject_ksmodule3d.md "К следующему разделу")](kompasobject_methods.md "На уровень выше")](kompasobject_ksmaterialdlg.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс.](kompasobject.md).

Аналог данного метода при использовании API экспортных функций - [ksModuleSpecification](ksmodulespecification.md).

Синтаксис Automation:

long ksModuleSpecification (BOOL attach);

Входной параметр:

| Attach | \- признак выполняемого действия: 1 - включить работу со спецификацией, 0 - выключить работу со спецификацией. |
| --- | --- |
  
Возвращаемое значение:

| 1 | \- если был инициирован процесс включения или отключения возможности работы со спецификацией, |
| --- | --- |
| 0 | \- в случае неудачного завершения. |
  
Примечание:

Проверить, включена или отключена возможность работы со спецификацией, можно с помощью метода [KompasObject](kompasobject_ksismodulespecificationactive.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |