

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


| » Нет разделов более высокого уровня « GetTableName, GetColumnName - пример использования | Scroll |
| --- | --- |
  
char buf[128],nameOBDC[128]; //имя источника данных

//создать объект, обслуживающий базу данных

reference bd = CreateDB ("ODBC_DB");

if (ConnectDB (bd, nameOBDC)) {

if (GetTableName (bd, buf, 128, 'F')) {

do {

Message(buf);

if (GetColumnName (bd, buf, buf, 128, 'F')) {

do {

Message(buf);

} while (GetColumnName (bd, buf, buf, 128, 'N'));

}

} while (GetTableName (bd, buf, 128, 'N')) ;

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |