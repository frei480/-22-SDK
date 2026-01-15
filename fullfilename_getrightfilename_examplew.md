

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


| » Нет разделов более высокого уровня « FullFileNameW, GetRightFileName - пример использования, Unicode | Scroll |
| --- | --- |
  
void FileNameW_Example (void) {

LPWSTR s2;

//выделим буфер

s2 = new char [6];

strcpy(s2, "1.cdw");

unsigned int size2, size1;

//получим полное имя и поместим его в s2

size1=strlen( s2 ) 1;

if ((size2=FullFileNameW( s2, s2, size1 )) > size1) {

//требуемая длина size2 > size1, которую мы предоставили

delete [] s2;

s2 = new char[size2];

GetRightFileName(s2, size2);

}

}; /* FileName_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |