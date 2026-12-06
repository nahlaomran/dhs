---
title: "Assignment 3"
last_modified_at: 2026-09-24T12:00:00-05:00
tags:
  - static sites
  - Markdown
  - Interactive Map
  - R
  - F26
---
Done By: Nahla and Nora 

<h1>Mapping Egypt’s Social Elite: Residential Patterns, Professions and Club Memberships in Who’s Who in Egypt and the Near East (1948–1951)<h1>



<h2>Introduction</h2>

<p>Historical directories can reveal much more than the names and occupations of the people they record. They can also provide insight into social relationships, professional networks and the ways individuals occupy urban spaces. For this project, we used Who’s Who in Egypt and the Near East, a historical biographical and professional directory published in Cairo by Paul Barbey Press between 1948 and 1951. The directory records information about prominent individuals, including their residential and office addresses, professions, education, car ownership and club memberships.<p>

<p>We chose this source because we were interested in investigating whether there was a relationship between where individuals lived, their professions and the clubs to which they belonged. In particular, we wanted to explore whether people living in the same neighbourhood shared similar professional backgrounds or social affiliations. By extracting this information into a structured dataset and visualizing residential addresses on an interactive map, we hoped to identify geographical patterns within Egypt’s professional and upper social circles.<p>

<p>Our initial expectation was that residential proximity might correspond to particular club memberships. However, our findings were more varied than we anticipated. Although we identified some concentrations of individuals and recurring memberships, there was no consistent relationship between residential location, profession and club affiliation.<p>

<div style="width:100%; height:auto;">
<img
  src="{{ '/assets/images/Sourceimage.png' | relative_url }}"
  alt="Sourse image"
  style="width:100%; height:auto%; display:0;">
</div>
An example of the biographical and professional information recorded in Who’s Who in Egypt and the Near East.



<h2>Choosing the source and its historical context</h2>

<p>The directory captures Egypt during the final years of the monarchy, following the Second World War and shortly before the 1952 revolution that ended royal rule. This makes it an interesting source for examining the social and professional networks of the period. However, it is important to recognize that the directory does not represent Egyptian society as a whole. It focuses primarily on prominent individuals, including lawyers, government officials, diplomats, businessmen, academics and company directors. Our dataset therefore provides a partial picture of a particular social group rather than a representative account of the Egyptian population.<p>

<p>To understand the historical context, we consulted Joel Beinin’s chapter, “Egypt: Society and Economy, 1923–1952,” in The Cambridge History of Egypt. Beinin discusses the political and economic structures that shaped Egyptian society during this period, including the influence of landowners, business interests and colonial power. His discussion helps situate the individuals recorded in the directory within a society characterized by significant economic and political inequalities. The directory also provides an opportunity to consider the professional positions held by individuals during this period, including those working in government institutions, banks, universities and private companies.<p>

<p>We also consulted James Moore’s article, “Making Cairo Modern? Innovation, Urban Form and the Development of Suburbia, c. 1880–1922.” Moore examines the development of Cairo’s suburban neighbourhoods, including Zamalek and Maadi, and demonstrates that these areas were shaped by changing patterns of investment, transportation and urban development. This background was useful when interpreting the geographical concentrations that appeared on our map. Nevertheless, because Moore’s article examines an earlier period, we cannot assume that neighbourhoods retained exactly the same social characteristics by 1948–1951.<p>



<h2>Selecting and modeling the data</h2>

<p>We did not extract the entire directory. Instead, we focused on selected pages, particularly entries under letters such as A, E and S, among others. We chose these sections partly because surnames beginning with these letters were more likely to include Egyptian names, helping us focus our dataset on individuals connected to Egypt. We also wanted to collect enough entries to create a meaningful geographical visualization.<p>

<p>Another consideration was that the directory included individuals residing outside Egypt. We therefore filtered the extracted information to focus on people whose residences were in Egypt rather than including international entries.<p>

<p>We organized the dataset around four main categories: profession, residential address, club memberships and geographical coordinates. We included professions because we wanted to investigate whether people with similar professional positions tended to live in the same areas or share particular club memberships. Residential addresses allowed us to geocode the individuals, while club memberships provided an additional way to examine their social affiliations.<p>

<p>Importantly, we retained individuals for whom the directory did not record any club memberships. We did not want to exclude these entries simply because they lacked one of the variables we were interested in. Their inclusion allowed us to investigate whether everyone living in the same vicinity necessarily belonged to a social club. As our findings demonstrate, this was not the case.<p>


<div style="width:100%; height:auto;">
<img
  src="{{ '/assets/images/Spreadsheet.png' | relative_url }}"
  alt="Spreadsheet"
  style="width:100%; height:auto%; display:0;">
</div>

The spreadsheet with the columns for profession, residential address, club memberships, latitude and longitude. 



<h2>Using LLMs to extract and organize information</h2>

<p>We used ChatGPT and Claude to transform screenshots of the directory into a structured dataset. Our initial approach involved uploading screenshots and asking the model to identify individuals residing in Egypt and extract their relevant information. However, we encountered difficulties maintaining consistency across the extraction process. For example, when we continued providing screenshots, ChatGPT sometimes recorded only the city or neighbourhood rather than the complete residential address.<p>

<p>We therefore switched to Claude and restarted the extraction process. We initially asked it to focus on names, full residential addresses and club memberships, before later adding professions. One of our prompts was:
"Can you make a table with people's names, their full residential address, and the club memberships they have? Please include only individuals residing in Egypt, but retain those who do not have any recorded club memberships."

<p>We also had to clarify that we wanted the full address rather than a general location. This demonstrated how small differences in prompt wording could influence the structure and usefulness of the resulting dataset.<p>

<p>The source itself presented additional difficulties because some entries were written in French while others were in English. Some individuals had extensive biographical descriptions, whereas others had only a short professional description and an address. Claude translated some French information into English while extracting the data, making the resulting table more consistent but also introducing the possibility of translation errors.<p>

<p>Our experience relates to the research by Stewart Dean and Sanskriti Sinha (2025), who examine the use of LLMs to retrieve information from unstructured historical sources. Their research highlights the potential of LLMs to organize historical information while emphasizing the need for human supervision. Similarly, we found that the models accelerated the extraction process, but their outputs were not consistently accurate. We had to check information against the original directory and correct incomplete or incorrectly interpreted entries.<p>



<h2>Geocoding and visualizing the data</h2>

<p>Once we had organized the information in Google Sheets, we used the ezGeocode extension to convert residential addresses into latitude and longitude coordinates. This allowed us to transform textual addresses into geographical data that could be visualized. However, the geocoding process presented two main limitations.<p>

<p>First, ezGeocode imposed a limit of 250 results, meaning that we could not geocode more than 250 addresses through the extension. Although this restricted the number of individuals represented on our map, we did not find that it significantly affected the overall visualization. Much of our dataset was already concentrated around Cairo, so the limit actually made it somewhat easier to distinguish individuals living in other parts of Egypt. Rather than having the map dominated by the concentration of points in the capital, we could see the geographical distribution beyond Cairo more clearly. This was a limitation of the mapping process, but it did not substantially change the broader geographical picture we were trying to examine.<p>

<p>Second, we encountered inaccuracies in the coordinates generated by ezGeocode. For example, some addresses in Alexandria were assigned coordinates in locations such as Jerusalem, while other Egyptian addresses appeared in European countries, including France, Switzerland and Belgium. Importantly, both my partner and I used the same ezGeocode extension and received the same incorrect coordinates for these addresses. This suggested that the errors were not simply the result of individual mistakes during data entry, but potentially reflected a limitation in how the extension interpreted the addresses. We suspected that the tool became confused by some of the historical street and place names, particularly because several entries were written in French rather than English. The mixture of languages, historical spellings and abbreviated street names may have made it more difficult for the extension to recognize the intended Egyptian locations correctly.<p>

<p>These inaccuracies demonstrated that geocoding is not simply a neutral process of converting addresses into coordinates. It also depends on how a tool interprets place names and geographical information. In our case, the extension produced identical errors for both of us, meaning that we had to recognize that the resulting coordinates could not always be trusted and needed to be checked against the original addresses.<p>



<div style="width:100%; height:auto;">
<img
  src="{{ '/assets/images/Uniofalex.png' | relative_url }}"
  alt="Uni of alex"
  style="width:100%; height:auto%; display:0;">
</div>
University of Alexandria mapped outside of Egypt.



<p>After geocoding, we imported the CSV dataset into Kepler.gl to create an interactive map. The map allowed us to visualize the residential distribution of the individuals and identify concentrations around Cairo, including Zamalek, Maadi, Garden City and other neighbourhoods, as well as Alexandria and other Egyptian cities. However, several individuals shared identical or very similar coordinates, causing points to overlap. This made it difficult to distinguish every individual visually, although the underlying dataset retained separate records.<p>

<p>Ian Gregory and his co-authors, in “Modeling Space in Historical Texts,” discuss the importance of transforming geographical information in historical sources into structured data that can be explored spatially. Our project demonstrates this process: addresses that initially appeared as textual details in a directory became coordinates that could be compared and visualized. Nevertheless, the final map reflects the decisions and limitations involved in extraction, cleaning and geocoding, rather than providing a complete or neutral representation of historical reality.<p>

<div style="width:100%; height:70vh;">
  <iframe
    src="{{ '/assets/maps/eygptdirectory.html' | relative_url }}"
    style="width:100%; height:100%; border:0;"
    loading="lazy">
  </iframe>
</div>
Interactive Map 



<h2>Findings: The relationship between residence, profession and club membership</h2>

<p>Our initial expectation was that individuals living in the same neighbourhood would be more likely to share club memberships. We were particularly interested in whether people living in areas such as Zamalek and Maadi belonged to similar social institutions. However, the results did not reveal a consistent pattern linking residential location, profession and club membership.<p>

<p>We did identify some interesting concentrations. In Maadi, five out of the eight individuals identified by the LLM had an M.S.C. membership, which we interpreted as Maadi Sporting Club. In Alexandria, eight individuals had an A.S.C. membership, which we interpreted as Alexandria Sporting Club. These observations suggest that some memberships may have been associated with particular residential areas. However, the numbers are relatively small and should not be treated as representative of the wider population.<p>

<p>In other areas, the results were less consistent. Zamalek residents had a variety of different club memberships, rather than one dominant affiliation. We also noticed that living close to a particular club did not necessarily mean that an individual belonged to it. For example, even individuals living relatively close to Gezira Sporting Club did not necessarily have a recorded membership there. This challenged our initial assumption that geographical proximity might correspond to club affiliation.<p>

<p>The individuals without recorded club memberships were particularly important to this finding. We wanted to retain them because excluding them would have created the impression that everyone in a particular neighbourhood belonged to one or more clubs. Their inclusion showed that even people living in the same vicinity did not necessarily share the same social affiliations. Some individuals had several memberships, while others had none. One individual in our observations had as many as seven recorded memberships. This variation suggests that individuals had different social networks and affiliations, even when they shared similar residential surroundings.<p>

<p>Rather than revealing a uniform social structure, our dataset therefore highlights a degree of individuality within the group. Profession, residence and club membership did not always correspond in predictable ways. The directory provides evidence of overlapping social and professional networks, but it does not establish that people living in the same neighbourhood necessarily participated in the same social institutions.<p>

<p>We also considered comparing present-day membership prices for Maadi Sporting Club and Alexandria Sporting Club. However, these prices cannot be used to establish the economic exclusivity of the clubs during the late 1940s and early 1950s, since we could not identify their historical membership fees. We therefore did not use contemporary prices as evidence of historical membership costs.<p>



<h2>Findings: The relationship between residence, profession and club membership</h2>

<p>Our initial expectation was that individuals living in the same neighbourhood would be more likely to share club memberships. We were particularly interested in whether people living in areas such as Zamalek and Maadi belonged to similar social institutions. However, the results did not reveal a consistent pattern linking residential location, profession and club membership.Our initial expectation was that individuals living in the same neighbourhood would be more likely to share club memberships. We were particularly interested in whether people living in areas such as Zamalek and Maadi belonged to similar social institutions. However, the results did not reveal a consistent pattern linking residential location, profession and club membership.<p>

<p>We did identify some interesting concentrations. In Maadi, five out of the eight individuals identified by the LLM had an M.S.C. membership, which we interpreted as Maadi Sporting Club. In Alexandria, eight individuals had an A.S.C. membership, which we interpreted as Alexandria Sporting Club. These observations suggest that some memberships may have been associated with particular residential areas. However, the numbers are relatively small and should not be treated as representative of the wider population.<p>

<p>In other areas, the results were less consistent. Zamalek residents had a variety of different club memberships, rather than one dominant affiliation. We also noticed that living close to a particular club did not necessarily mean that an individual belonged to it. For example, even individuals living relatively close to Gezira Sporting Club did not necessarily have a recorded membership there. This challenged our initial assumption that geographical proximity might correspond to club affiliation.<p>

<p>The individuals without recorded club memberships were particularly important to this finding. We wanted to retain them because excluding them would have created the impression that everyone in a particular neighbourhood belonged to one or more clubs. Their inclusion showed that even people living in the same vicinity did not necessarily share the same social affiliations. Some individuals had several memberships, while others had none. One individual in our observations had as many as seven recorded memberships. This variation suggests that individuals had different social networks and affiliations, even when they shared similar residential surroundings.<p>

<p>Rather than revealing a uniform social structure, our dataset therefore highlights a degree of individuality within the group. Profession, residence and club membership did not always correspond in predictable ways. The directory provides evidence of overlapping social and professional networks, but it does not establish that people living in the same neighbourhood necessarily participated in the same social institutions.<p>

<p>We also considered comparing present-day membership prices for Maadi Sporting Club and Alexandria Sporting Club. However, these prices cannot be used to establish the economic exclusivity of the clubs during the late 1940s and early 1950s, since we could not identify their historical membership fees. We therefore did not use contemporary prices as evidence of historical membership costs.<p>



<h2>Ethical considerations and limitations</h2>

<p>An important ethical issue concerns the publication of residential addresses. Although the directory is publicly accessible through the American University in Cairo’s digital collections, this does not automatically mean that every form of republication is appropriate. Making precise residential addresses and identifiable names available through an interactive map could raise privacy and security concerns, including for descendants or people currently living at those locations.<p>

<p>To address this, we decided to anonymize the publicly accessible dataset and map. We use anonymous identifiers rather than individuals’ names and avoid displaying precise residential addresses publicly. Instead, we focus on neighbourhood-level geographical patterns. This allows us to retain the broader spatial information necessary for our analysis while reducing the risks associated with publishing identifiable personal information.<p>

<p>There are also methodological limitations. Our selection of pages was not random, as we deliberately focused on sections more likely to contain Egyptian surnames and relevant information. The dataset therefore reflects our selection criteria rather than the complete population recorded in the directory. LLM extraction, translation and geocoding also introduced possible inaccuracies. Furthermore, the absence of a recorded club membership does not necessarily mean that an individual did not belong to a club; it only means that the directory did not list one.<p>

<p>These issues also relate to Broman and Woo’s (2018) article, “Data Organization in Spreadsheets.” They emphasize consistency, clear variable names, one value per cell and a rectangular structure in which each row represents an observation and each column represents a variable. Our project encountered several of these challenges. Some addresses contained multiple residences, such as a primary address and a summer residence, while club membership cells could contain several affiliations. Entries also varied in language, spelling and the amount of information provided. We had to standardize the information and distinguish between missing information and entries explicitly recorded as having no membership. This demonstrated how important data organization is for making a historical dataset usable for analysis and visualization.<p>



<h2>Conclusion</h2>

<p>This project demonstrated how LLMs can help transform historical textual sources into structured spatial datasets. By extracting professions, residential addresses and club memberships from Who’s Who in Egypt and the Near East, we were able to visualize information that would otherwise have remained difficult to compare across individual entries.<p>

<p>Although we initially expected to find a stronger relationship between residential location, profession and club membership, our results were more varied. Some neighbourhoods showed recurring club affiliations, but proximity did not consistently correspond to membership, and individuals living in the same areas often had different social affiliations. The inclusion of people without recorded memberships was particularly valuable because it prevented us from treating neighbourhoods as socially uniform.<p>

<p>If we were to expand this project, we would examine more pages and potentially compare different editions of the directory to investigate whether residential patterns and social affiliations changed over time. We could also collect the historical addresses of the clubs themselves to examine their geographical relationship with members’ residences more directly. We would also be interested in using a different historical directory that records a wider range of social groups, allowing us to compare the residential patterns of different sections of Egyptian society.<p>

<p>Our project shows that historical directories can offer valuable insights into the spatial organization of social life, but that the resulting maps must be interpreted in light of the source’s limitations and the methodological decisions involved in creating them. The process of turning historical text into spatial data is not neutral: the pages selected, the prompts used, the information extracted and the coordinates generated all shape what can ultimately be seen and concluded.<p>



<h2>Citations and Link to Spreadsheet</h2>

<p>MOORE, JAMES. “Making Cairo Modern? Innovation, Urban Form and the Development of Suburbia, c. 1880–1922.” Urban History 41.1 (2014): 81–104. Web.<p>

<p>Daly, M. W., editor. The Cambridge History of Egypt. Cambridge: Cambridge University Press, 1998. Print. The Cambridge History of Egypt.<p>


 <https://docs.google.com/spreadsheets/d/1WE_DZpq6wZS5zxUod08bBoe_guHnAZP3BHTL8yswx2U/edit?usp=sharing> "Link to Spreadsheet" 



READY FOR GRADING 


