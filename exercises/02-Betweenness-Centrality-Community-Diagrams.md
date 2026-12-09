tool: https://colab.research.google.com/drive/1_alJgtuOxcscxhMqCUTQe094okKI8aoL

For this exercise I used my already created data (arrays of binary data for each suit) and created a network graph. For this I defined the suits [A:X] as the nodes and the values output by my Jaccard Index function as the edges. Where the similarity value was higher the edges were given a thicker line to indicate greater connection.
<img width="1189" height="1190" alt="network-threshold-0 20" src="https://github.com/user-attachments/assets/c5860137-4b9c-4245-89df-02d56296a338" />

At this point I felt I was missing details within the data so I created two more network graphs with lower thresholds
<img width="1189" height="1190" alt="network-threshold-0 1" src="https://github.com/user-attachments/assets/66c92a53-194c-42ce-904e-ecaf3b15beee" />
<img width="1189" height="1190" alt="network-threshold-0 01" src="https://github.com/user-attachments/assets/32586dd4-2a33-491c-ba5e-6a7d6763741d" />


My next step was to look for a Betweenness Centrality, a step I had previously done in a Week 7 exercise, using this as a basis I created a function for betweenness centrality 
<img width="236" height="661" alt="image" src="https://github.com/user-attachments/assets/4daa8ce1-ea2f-45a4-a3d2-6193b9225321" />



I then created a visual with a colour code to help distinguish the communities identified by my betweenness centrality function
<img width="1189" height="1190" alt="communit-colour-coded-network" src="https://github.com/user-attachments/assets/38e7c23d-8d7d-4602-a253-d85d31114be2" />


The aim of this exercise was to identify the communities which exist within the broader community of the "Eng cult"
Skills Practiced: create network graph, betweenness centrality, visualize communities
