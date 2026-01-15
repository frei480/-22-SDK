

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


| » Нет разделов более высокого уровня « IsEnableTaskAccess - пример использования | Scroll |
| --- | --- |
  
//проверяем доступ к задаче

bool flagEnableTaskAccess = IsEnableTaskAccess();

Message (flagEnableTaskAccess ? "Доступ разрешен" : "Доступ запрещен");

if (flagEnableTaskAccess)

{

//запрещаем доступ

EnableTaskAccess (0);

//проверяем доступ к задаче

flagEnableTaskAccess = IsEnableTaskAccess();

Message (flagEnableTaskAccess ? "Доступ разрешен" : "Доступ запрещен");

EnableTaskAccess (1); // разрешить доступ

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |