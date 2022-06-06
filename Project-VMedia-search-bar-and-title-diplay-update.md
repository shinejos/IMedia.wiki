![image](https://user-images.githubusercontent.com/30470682/172131381-cf3765a1-aded-4c2d-ba0f-4c252e48757b.png)

Test Task for Project Manager Candidate

What you have:
1.	You have 2 images:

          First 'as is' - this is how our search looks now in application. You are able to search by TV programs and Crave provider items.

         Second 'to be' - this image you got from the stakeholder. Stakeholder has put in this image how he wants search to look like after improvement.

2.	You have access to application, you can play with it in any way.
3.	You know that we have 4 main teams working to maintain application performance: Application developers, Backend developers (API and Database), Designers. 
4.	You have access to all resources, and you have an aim to fulfill stakeholder and implement this search page the best way.

What you need to do:
1.	Make a top level plan of what to do;
2.	Create a list of questions to solve in order to get all details;
3.	Create a structure of tasks with requirements, which you are going to transmit to our teams to make search page;
4.	Be as specific and descriptive as you can;
5.	Figure out risks and your steps in risk management;
6.	Figure out estimates - how long every part may take and why.


‘as is’:

![image](https://user-images.githubusercontent.com/30470682/172131753-9d06aebe-318a-497c-a6f9-f58f719f2ce6.png)

“to be”:

![image](https://user-images.githubusercontent.com/30470682/172131898-639c6268-ae23-4d77-8c15-9220b84ce06c.png)

List of questionnaires for feature expected.
1.	Do the search bar need to be floated in Right ,left , bottom or at top or need to be a fixed one.
2.	Do the user expect the cashing of the past history data and recommend it as priority for the latest search
3.	Do the application should have a section to show past search items and played media file history in user account
4.	Do the search items should support cast and crew? 
5.	Do search items should show recommendation like if type God show recommendation like “God father”, Godzilla” etc..
6.	Do the search items should have a local language title search option? 
7.	Do a google search console API needed along with the site for a better result
8.	The redesign of the page and search page feature may need the rendering logic to be redesigned and change in DB table structure so do we need to keep a backward compatibility for the old code and sections for the transmission
9.	Is a version number code versioning done in code level for executing new or old version code like WS_CODEVER 10.1 and implemented code version wise execution
10.	What are the current performance parameters followed and please list it. Do you want to improve anything more and tell the expectations? 
11.	Any other items to be consider while we do update the application like future feature integration that need to be consider now so it will be easier for transmission and avoid over heads
12.	Do we need to provide a more customized dedicated search page for a better filter on the search criteria parameters

Project VMedia Feature update

Feature to Be
1.	Add a customized feature rich search bar with search option in various media sections and media recommendations 
2.	A more customized search page with more filter options should be provided
Media Sections to be built 
1.	Chanell’s
2.	Live TV
3.	Movies On demand
4.	TV shows On demand
5.	Cast and crew

Search option to be built (Bottom or on the top )
Top Level plan to Do 
Search Bar features 

1.	A search bar option with search in all sections or in each section mentioned in the earlier section along with an recommendation intelligence like if search start with “god” should shown “Godzilla”,”god father “ etc as recommendation as a drop down along with the corresponding sections 
 Reference pic 
![image](https://user-images.githubusercontent.com/30470682/172132491-ae6337e9-7816-4937-a224-5e4d045e9cf8.png)

 (Recommended as minimal user selection and populate automatically using JavaScript on fly and user friendly)

Or
 
![image](https://user-images.githubusercontent.com/30470682/172132533-55cf2664-0d87-450a-9e38-8c42ec06f48b.png)

Redesign of the media listing page with search page as like
 
![image](https://user-images.githubusercontent.com/30470682/172132658-0d7e862d-0130-4f82-82e5-571e2bc266d2.png)

Search Resultant page
1.	A page to display the search results in a tiled or tabular form


Project module to be updated.
1.	Front End Module
      	UI-UX design for Media display page
      	UI-UX design for search bar with sub categories
      Script coding and HTML conversion for UI – UX after final approval
2.	Back End Module coding
3.	DB Table and update module
4.	Testing and performance profiling
5.	Mobile compatibility for the UI -UX designed and optimize for different module
6.	A page for the search results
Task schedule for each team

1.Front End Module design
           UI-UX design for Media display page
           The UI UX should be like as given as like ‘to be’ expected features (Tasks)
1.	Show the last played duration on bottom of the thumb nail 
2.	Show the media details and its cast and other information on click and mouse hover
3.	More option to direct to a dedicated page media display for corresponding sections
4.	A right arrow and left arrow to navigate to the items in the same list
5.	Click on Cast and crew section item should display related titles for the corresponding individual profile in mouse hove and also in a dedicated page
6.	A media recommendation page or a section on the bottom with tracking user activity using AI.
   	UI-UX design for search bar with sub categories
1.The search bar should be designed to be available in all pages of the website and be 
                 a common library element that should be included in all pages
2. Facilitate the page either on top or bottom of the page with the facility of search in sub items and also with all (please refer the top section for a sample)
       Approval process for the UI- UX design and enhancements should be done through daily scrum meetings and with client meeting and management. 
If got finalized it will be send for the HTML conversion and take care on make it into modules as CSS files and all in a standard 
Back End Module coding
Code modules
1.	DB connection class module
A mock class that explains some of the general implementation .This can expand with user requirement update with base classes hierarchy
Other classes 
Structure for userright; 
Struct userright
{
    Bool userright1;
     bool userright2;
     bool userright3;
     bool userright4;
}
       Structure for usrdevice
Struct userdevice
{
    Int desktop;
     int mobile;
    Int tabdevice;
}

A class to be implemented for the single login with different devices
Along with the DBconnection

Class IMediaCls_DbConnection
{
Private:
      String s_name;
      String s_pass;
      userright a_userrights;
      userright a_devicelist;
Public:
     IMediaCls_DbConnection()
      Bool IsUser(string name,string pass);
      Bool GetUserRights(userright useraray);
      Bool GetUserDEvicelist(userdevice devicelist);
      Bool SetUser(string name,string pass);
      Bool SetUserRights(stringary useraray);
      Bool SetUserDEvicelist(stringarray devicelist);
}

2.	Log system class module (static module) 
   Class IMediaCls_LogSystem
{
Private:
        Filesystem m_file;
        String logstring;
 Public:
         IMediaCls_LogSystem();
         Bool SetFileOpen(string filename)
         string formatLogstring(string filestring)
         string writetofile(string filestring)
         string updatefile(string filestring)
        Bool closeFile();
 }  

3.	Media Display section class module
Class TitleCastInfo
{
Private :
   String MainActor;
   String Actress;
string SupportingActor
String SupportingActress;
String SupportingActor1;
String SupportingActor2
String SupportingActor3;
String DirectorName;
String StoryBy;
String ScreenPlay;
String PhotoGraphy;
String camera;
String Transportation;
String BackgroundScore;
String MusicDirector;

Public:
      	Void SetMainActor(string s_mainactor);
      	String GetMainActor(String s_MainActor);
      	Void SetMainActress(string s_mainactress);
      	String GetMainActress(String s_MainActress);
     	 Void Set SupportingActor (string s_ SupportingActor);
      	String GetMainActor(String s_MainActor);

}
Class MediaChannelsArr
{
Private:
ObjArray<TitleCastInfo> m_TitlecastMediaChannels;
IDBConnection m_DbConnection;
Public:
              Virtual Bool GetMediaChannels(m_DbCoonection,  m_TitlecastMediaChannels) = 0;
              Virtual   TitleCastInfo  Get GetTitle (int TitleIndex ) = 0;
             Virtual TitleCastInfo  Get GetTitle (string Titlename ) = 0;

}

Class IMediaChannels  : public MediaChannelsArr
{
Private :
ObjArray<TitleCastInfo> m_Titledetails;
Public:
TitleCastInfo SetMediaChannels(ObjArray<TitleCastInfo>)
Bool GetMediaChannels(m_DbCoonection,  m_TitlecastMediaChannels) ;
 Virtual   TitleCastInfo  Get GetTitle (int TitleIndex ) ;
 Virtual TitleCastInfo  Get GetTitle (string Titlename );
}
Class IMedia_LiveTvInfo : public MediaChannelsArr
{
Private :
Public:
         Bool GetMediaChannels(m_DbCoonection,  m_TitlecastMediaChannels);
 Virtual   TitleCastInfo  Get GetTitle (int TitleIndex ) ;
 Virtual TitleCastInfo  Get GetTitle (string Titlename );
}

Class IMedia_MoviesOnDemand : public MediaChannelsArr
{
Private :
ObjArray<TitleCastInfo> m_Titledetails;
Public:
	 Bool GetMediaChannels(m_DbCoonection,  m_TitlecastMediaChannels);
     Virtual   TitleCastInfo  Get GetTitle (int TitleIndex ) ;
     Virtual TitleCastInfo  Get GetTitle (string Titlename );
}

Class IMedia_TVShowsOnDemand : public MediaChannelsArr
{
Private :
ObjArray<TitleCastInfo> m_Titledetails;
Public:
           Bool GetMediaChannels(m_DbCoonection,  m_TitlecastMediaChannels);
   Virtual   TitleCastInfo  Get GetTitle (int TitleIndex ) ;
   Virtual TitleCastInfo  Get GetTitle (string Titlename );
}

Class IMediaCastAnd Creaw 
{
Private :
StringArray m_castAndCrew;
Public:
StringArray  GetcastAndCrew GetCastandCrews(m_DbCoonection,);
Bool DispcastAndCrew(    StringArray m_castandCrew);
}

4.	Search class module implementation with cashing (cashing for recuring search items)
Class prototype for the media cashe for minimizing DB hit and improve DB performance
Static Class IMediaCashe
{
	Private:
		ObjArray<TitleCastInfo> m_RecurringCashe;
	public:
                 Bool AddRecurringItemToCashe(TitleCastInfo m_titleinfo);
		Bool AddRecuringItemsToChashe(,string Title , ObjArray<TitleCastInfo> m_RecurringCashe);
}

class prototype for mediasearch

Class  IMediaSearch
{
	Private:
        	String mainstr;
        	String SubStringSer
        	String SubStringser1
		ObjArray<TitleCastInfo> m_cashestruct;
		map<string, TitleCastInfo> m_mapcashe;
     Public:
         	ObjArray<TitleCastInfo> SearchItem(mainstr);
		ObjArray<TitleCastInfo> SearchItem(mainstr, SubStringser1);

		AddcasheItem(string,	TitleCastInfo,int repeatcnt);
		AddCasheItem(string,objArray< TitleCastInfo> , int repeatcnt);
}
5.	The Resultant search page items will  be directed to a search result page



Risk and Risk Management
  The following are the expected risks in implementing the features 
1.	Change in DB structure and optimizing to adopt the new additions and change
Solution: Proper Branching in coding and DB design to make sure the changes not affect the existing application and its performance.

After all, changes the primary team will be do unit testing and will report on the parameters they found including a stress test and unit test cases done on each merge of the code.
2.	The search algorithm performance on DB and also recuring searching 
Solution The application will cache the search result on each user and if the user again searches for same item it will cashed in locally and secondary in server level. If any update to corresponding cashed item it will be updated through flags. The DB hit will be minimal so will be more optimized
3.	Indexing issue of the DB
Solution: For every update make sure the DB will be properly indexed with primary key


Apart from the above coding risk the following are the risks can have from the team
 
1.	Absentees of a member for the delivery
Solution: Secondary member as team member for each module with same skill and daily involvement and if needed spend more time for the delivery and appreciate him for his contribution
2.	Stuck on development due to technical issues raising
Solution: A daily scrum meeting on the issues and solutions if can be given immediately and also a technical mentor in corresponding area will be available for resolving issues .
3.	R & D items to develop
Solution: R& D items will be mostly taken care by the senior members and it will be started from beginning of the project and prototypes or any will be bring to he project in between to save delivery time. A daily review on this will be done to make it progress and help the members to move ahead.
4.	Performance and functionality issues and optimization
Solution :A unit testing on each module developed to check performance and functionality for the standards that are defined and satisfy with the standards. This will also be done on integration testing after the merging of the modules

All the issues and features will be tracked and make sure the project is on time line using Jira or github or excel sheet spread along with the team members and a open forum to address issues and accept new ideas for improving the existing process will adapt within the team.
5.	Lack of specific talent or resource
A situation for which a special skill need to be hired and it cannot be not easy to find in market 

Soloution : a senior member along with a junior member can be assigned for this and pick the module till we get a new experienced resource. Some times they will get adapted to the new one and no need of the new resource


Time Line spread for the project Available with the spread sheet 




