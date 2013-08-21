If you are a hardware developer interesting in adding an API to your device. The [[steward|Steward]] supports two standard protocols which a device can choose to support and be "Thing System native."

* If a thing needs to report sensor readings, or an event happening, to the [[steward|Steward]] it can implement the [[Thing Sensor Reporting Protocol (TSRP)|Thing-Sensor-Report-Protocol-(TSRP)]]. This is a simple multicast UDP based protocol. The repository contains [example code for Arduino and iOS](https://github.com/TheThingSystem/steward/tree/master/things/examples) to help developers add the [[Simple Thing Protocol|Simple-Thing-Protocol]] to their things.

* If a thing is capable not just of reporting sensor readings, or events, but also of performing actions then it can implement the [[Simple Thing Protocol|Simple-Thing-Protocol]]. This protocol is more complex that the [[reporting protocol|Thing-Sensor-Report-Protocol-(TSRP)]], and is a websocket based protocol, but allows the [[steward|Steward]] to interact with the remote thing. Both to ask for sensor readings, instead of just passively waiting for them to be reported, but also to ask it to perform an action, e.g. turn a light on or off. These smart devices normally have a programmable environment. Examples of this sort of thing include smart phones, tablets, and the things that attach to them, such as Motrr's Galileo, Romotive's Romo, the Swivl, and so on. 

##Building TSRP Things

Building things using the [[Thing Sensor Report Protocol|Thing-Sensor-Report-Protocol-(TSRP)]] is fairly easy. Let's take a simple example of a pressure mat connected to an [Arduino Ethernet](http://arduino.cc/en/Main/ArduinoBoardEthernet) board.

![Wiring Diagram](images/pressure.mat.png)


    #include <Dhcp.h>
    #include <Dns.h>
    #include <Ethernet.h>
    #include <EthernetClient.h>
    #include <EthernetServer.h>
    #include <EthernetUdp.h>
    #include <util.h>
    
    #include <SPI.h>

    int requestID = 1;
    unsigned long lastCallbackTime = 0;// the last time the data was written

    // The MAC address of your Ethernet board (or Ethernet Shield) is located on the back of the curcuit board.
    byte mac[] = { 0x0, 0xA2, 0xDA, 0x0D, 0x90, 0xE2 };  // Arduino Ethernet
    
    char packetBuffer[512];
    
    PROGMEM prog_char *loopPacket1 = "{\"path\":\"/api/v1/thing/reporting\",\"requestID\":\"";
    PROGMEM prog_char *loopPacket2 = "\",\"things\":{\"/device/sensor/arduino/seated-mat\":{\"prototype\":{\"device\":{\"name\":\"7-10# Chair Occupancy Sensor Mat\",\"maker\":\"RECORA\"},\"name\":\"true\",\"status\":[\"present\",\"absent\",\"recent\"],\"properties\":{\"contact\":[\"on\",\"off\"]}},\"instances\":[{\"name\":\"Pressure Mat\",\"status\":\"present\",\"unit\":{\"serial\":\"";
    PROGMEM prog_char *loopPacket3 = "\",\"udn\":\"195a42b0-ef6b-11e2-99d0-";
    PROGMEM prog_char *loopPacket4 = "-mat\"},\"info\":{\"contact\":\"";
    PROGMEM prog_char *loopPacket5 = "\"},\"uptime\":";
    PROGMEM prog_char *loopPacket6 = "}]}}}";
    
    // All TSRP transmissions are via UDP to port 22601 on multicast address '224.192.32.19'.
    EthernetUDP udp;
    IPAddress ip(224,192,32,19);
    unsigned int port = 22601;   
    
    const int buttonPin = 7;
    int buttonState;             
    int lastButtonState = LOW;
    int sentPacket = 0;
    
    long lastDebounceTime = 0;  
    long debounceDelay = 50; 
    
    void setup() {
      pinMode(buttonPin, INPUT);
      
      Serial.begin(9600);
      Serial.println("Starting...");
      while(!Serial) { }
      
      Serial.println("Waiting for DHCP address.");
      if (Ethernet.begin(mac) == 0) {
        Serial.println("Error: Failed to configure Ethernet using DHCP");
        while(1) {  }
      } 
     
      udp.beginMulti(ip,port);
    }

    void loop() {
      int reading = digitalRead(buttonPin);
      
      if (reading != lastButtonState) {
        lastDebounceTime = millis();
      } 
      if ((millis() - lastDebounceTime) > debounceDelay) {
        buttonState = reading;
        if ( buttonState && !sentPacket ) {
           Serial.println("Sending contact = on");               
           sentPacket = 1;
           
           char buffer[12];
           strcpy(packetBuffer,(char*)pgm_read_word(&loopPacket1) );
           strcat(packetBuffer, itoa( requestID, buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket2) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket3) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket4) );
           strcat(packetBuffer, "on");
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket5) );
           strcat(packetBuffer, itoa( millis(), buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket6) );
    
           Serial.println(packetBuffer); 
           udp.beginPacket(udp.remoteIP(), udp.remotePort());
           udp.write(packetBuffer);
           udp.endPacket();       
           requestID = requestID + 1;
          
        } else if ( !buttonState && !sentPacket ) {
           Serial.println("Sending contact = off");               
           sentPacket = 1;     
     
           char buffer[12];
           strcpy(packetBuffer,(char*)pgm_read_word(&loopPacket1) );
           strcat(packetBuffer, itoa( requestID, buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket2) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket3) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket4) );
           strcat(packetBuffer, "off");
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket5) );
           strcat(packetBuffer, itoa( millis(), buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket6) );
    
           Serial.println(packetBuffer); 
           udp.beginPacket(udp.remoteIP(), udp.remotePort());
           udp.write(packetBuffer);
           udp.endPacket();      
           requestID = requestID + 1;
           
       }
        
      }
      
      if ( lastButtonState != reading ) {
         sentPacket = 0; 
      }  
      lastButtonState = reading;
  
      if ((millis() - lastCallbackTime) > 60000) {
          callback();
          lastCallbackTime = millis();
      }
      
    }
    
    void callback() {
      
          if ( buttonState ) {
           Serial.println("Sending heartbeat (on)");               
           sentPacket = 1;
       
           char buffer[12];
           strcpy(packetBuffer,(char*)pgm_read_word(&loopPacket1) );
           strcat(packetBuffer, itoa( requestID, buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket2) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket3) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket4) );
           strcat(packetBuffer, "on");
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket5) );
           strcat(packetBuffer, itoa( millis(), buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket6) );
    
           Serial.println(packetBuffer); 
           udp.beginPacket(udp.remoteIP(), udp.remotePort());
           udp.write(packetBuffer);
           udp.endPacket();       
           requestID = requestID + 1;
          
        } else {
           Serial.println("Sending heartbeat (off)");               
           sentPacket = 1;     
     
           char buffer[12];
           strcpy(packetBuffer,(char*)pgm_read_word(&loopPacket1) );
           strcat(packetBuffer, itoa( requestID, buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket2) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket3) );
           for (byte thisByte = 0; thisByte < 6; thisByte++) {
             sprintf(buffer, "%x", mac[thisByte] );
             strcat(packetBuffer, buffer); 
           }   
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket4) );
           strcat(packetBuffer, "off");
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket5) );
           strcat(packetBuffer, itoa( millis(), buffer, 10) );
           strcat(packetBuffer,(char*)pgm_read_word(&loopPacket6) );
    
           Serial.println(packetBuffer); 
           udp.beginPacket(udp.remoteIP(), udp.remotePort());
           udp.write(packetBuffer);
           udp.endPacket();      
           requestID = requestID + 1;
               
       }
    }
  
  
