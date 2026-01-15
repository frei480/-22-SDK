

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


| » Нет разделов более высокого уровня « ksGetRelativePathFromFullPath - пример использования | Scroll |
| --- | --- |
  
char mainName[250];

//имя задающего файла

if((::ChoiceFile("*.*", "Все файлы (*.*)|*.*|", mainName, 250))){

char fileName[250];

if((::ChoiceFile("*.*", "Все файлы (*.*)|*.*|", fileName, 250))){

char relName[250];

//относительный путь

::ksGetRelativePathFromFullPath(mainName, //полный путь к задающему файлу

fileName, //полный путь к требуемому файлу

relName, //(результат) относительный путь к требуемому файлу (без общей с задающим файлом части пути)

250); // размер буфера

string mess = "Задающий файл - ";

mess = mainName;

mess = " \n";

mess = "Полный путь -";

mess = fileName ;

mess = " \n";

mess = "Относительный путь -";

mess = relName ;

Message ((char*)mess.c_str());

//полный путь

char fullName[250];

::ksGetFullPathFromRelativePath(mainName, //полный путь к задающему файлу

relName, //относительный путь к требуемому файлу (без общей с задающим файлом части пути)

fullName, //(результат) полный путь к требуемому файлу

250); // размер буфера

mess = "Задающий файл - ";

mess = mainName;

mess = " \n";

mess = "Относительный путь -";

mess = relName ;

mess = " \n";

mess = "Полный путь -";

mess = fullName;

mess = " \n";

Message ((char*)mess.c_str());

}

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |