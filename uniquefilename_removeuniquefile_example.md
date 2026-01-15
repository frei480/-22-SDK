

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


| » Нет разделов более высокого уровня « UniqueFileName, RemoveUniqueFile - пример использования | Scroll |
| --- | --- |
  
char fileName[255];

char buf[128];

FILE * f;

void CreateSysFile() {

f = fopen(fileName ,"rt");

fputs("Это служебная информация",f);

fclose(f);

}

void ReadSysFile() {

f = fopen(fileName ,"rt");

fgets(buf, 128, f);

Message(buf);

fclose(f);

}

void UniqueFile_Example (void) {

//запросили имя служебного файла

UniqueFileName(fileName, 255);

CreateSysFile();

ReadSysFile();

//удалить служебный файл

RemoveUniqueFile(fileName);

}; /* UniqueFile_Example */

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |