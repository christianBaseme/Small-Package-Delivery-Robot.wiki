# Welcome to the Small-Package-Delivery-Robot wiki!

Small Distance Small Package Delivery Robot

Christian Baseme

12/08/2022 ECE:3360 Embedded System

# Introduction
## Motivation and background 
My initial project was a checkout system however the project was not approved. Many unknown parts like the bar code reader. Like the professor said it would have been impossible to find the barcode that was compatible with the atmega328p microcontroller. Of Course I had wanted to do something especially after watching the videos from last year's class, but given my experience with labs I was afraid. Anyways, my first project was not approved, so I started thinking about another one. Professor advised me to work on a project with an i2c interface, and that seemed interesting but I was like if I am going to do something related to serial communication I might as well work on a UART interface device which seemed straight forward especially after lab5. The Bluetooth module hc-05 was something the instructor also encouraged students to use, that sparked my interest in working on bluetooth controlled and obstacle avoiding car kinda similar to what some students had worked on in the previous year’s class. The next challenge was to write another project proposal using the latter idea. After a moment of careful thinking I realized that we could apply the functionality of a robot that is controlled remotely in delivering low weight packages. So that’s how the idea for the Small Distance Small Package Delivery robot was born. 
### Goals/Specification
The goal for this was to create a robot that can function with little help from the human being as much as possible. The idea is given how prone human beings are to destruction it will be great to create tools that can function independently. And for this project using the ultrasonic sensor seemed a great idea to achieve the goal. For future I was intending to also add cameras, possibly replace the bluetooth functionality with wifi, IR (Infrared) sensor for motion detection. Am using “was” instead of “am” because these goals were set at the beginning of the project, and as I gain more knowledge on hardware and embedded systems my goals have been shifting.
## Implementation
Overview

![image](https://user-images.githubusercontent.com/111912353/227049570-3a422321-e35c-45ee-b935-78cd68e3771a.png)

Figure 1: completed car/robot, with bluetooth module on, 


![image](https://user-images.githubusercontent.com/111912353/227049979-edcb9e59-7d4d-4d2a-a34a-1a0809e18992.png)


Figure 3a): completed car/robot
### Component connection and communication
![image](https://user-images.githubusercontent.com/111912353/227050146-79e9e35b-3cef-4204-9dde-d7fbb2259d2e.png)

The robot was made up of four wheels, each wheel connected to a DC Motor. Then the DC motors were connected each to the L293D H driver. The L293D has 8 pins; two in the middle on both sides are connected ground while two on the ends are connected to enable, and VSS on the right and VCC on the left. VSS is connected to the 9v and the VCC is connected to the 5v. Look in the hardware section for a detailed figure. The rest are for connection for input voltage and output voltage. The input is connected to the microcontroller while the output is connected to the dc motors. The dc motors have two wires connected to it as seen in the picture. Both of these wires are connected to the L293D output voltage.The wires can function both ways. For movement/rotation the one wire is set to ground while the other is set to VCC. When the movement is desired to be reversed then the connections are reversed. Of Course you cannot disconnect and connect every time you want to change the direction of a moving car/robot. So using the microcontroller atmega328p i changed the direction of the rotation by setting the pin connected to the input corresponding to the output voltage. Go to figure 6 for a clear picture. In the software section the used functions for manipulation of the wheels are given.


![image](https://user-images.githubusercontent.com/111912353/227050208-21e29247-a983-4599-bdff-b39a8ed92451.png)

Figure 3b): component connection, circuit view.
Note the hm-10 is only written in words but not shown in the diagram

Then to achieve communication from human to the robot:  the bluetooth module which uses UART protocol was used to give commands to the microcontroller which was programmed with USART functions which facilitates serial communication. This part of communication is similar to what we did in lab5. For this project I used the serial monitor via arduino to test my car then switched to my phone which communicated with the  car via bluetooth app. Again I used voice commands and a regular preconfigured button for communication. The voice commands are processed by google, so that the app can capture the correct word said. Then using the programmed commands with in the app, the corresponding command is sent to the microcontroller which triggers an action 



### Hardware: 
Bluetooth module

![image](https://user-images.githubusercontent.com/111912353/227050323-73c62699-a9af-4253-ab72-e0dc0ae43313.png)
![image](https://user-images.githubusercontent.com/111912353/227050355-8c912092-0658-475f-8986-5d587c3b21c9.png)

Figure 4: Bluetooth modules, on the left is the HC-05 and on the right is the HM-10
The HC-05 is compatible with android devices while HM-10 is compatible with iOS devices. At first I bought the hc-05 module then found out that it was compatible with iOS so I had to borrow an android device from a friend. Then went on and bought the hm-10. I ended up using both since the PIN connections were similar. One difference is that HC-05 did not function when connected to 3.3v while HM-10 works well. However this capability of using low energy is what makes it compatible with iOS according to the BLE app store details. BLE is the iOS app that I use for bluetooth communication. For the android there are several, you just have to type in play store search “bluetooth control” and then select the app that works best for you.


DC Motors 

![image](https://user-images.githubusercontent.com/111912353/227050426-be663445-2cfa-4b32-9c40-a9d9d6694343.png)

Figure 5 a): Wheels and DC Motors

![image](https://user-images.githubusercontent.com/111912353/227050479-3f0a71aa-2d69-4e6f-8b89-db74211845d9.png)


Figure 5 b): Wheel connected to dc motor
L293D

![image](https://user-images.githubusercontent.com/111912353/227050528-f8e59404-f38c-472c-a6b7-78b209db2488.png)


Figure 6: L293D with pin connection mapping shown, photo credit goes to microcontrollerslab.com
Breadboard

![image](https://user-images.githubusercontent.com/111912353/227050572-b722e492-1526-4038-b935-fa097716e6c0.png)


Figure 7: breadboard used for circuit connection
Batteries

![image](https://user-images.githubusercontent.com/111912353/227050632-cd593d0a-21c4-449f-bb60-e4ae150924e5.png)


Figure 7: rechargeable batteries each 3.7v, all were used to run the car/robot. Thus the car was supplied with 14.8 v
 I increased the voltage after releasing that everytime the voltage was low the wheels were not moving. 



![image](https://user-images.githubusercontent.com/111912353/227050673-65129b4a-d6aa-45e9-83c4-7f0c5638e332.png)

Figure 8: schematic 1

![image](https://user-images.githubusercontent.com/111912353/227050698-f0397f00-fc96-4a60-a3be-2b357fc1fd38.png)


Figure 8: schematic 2

### Software
Main methods used for communication: USART_transmission() for writing to the serial monitor, this was later not important during the operation of the robot. However, for diagnosis during the development of the robot I wanted to know what was going on. USART_receive() for reading from the serial monitor, USART_init() to initialize to set baud rate, enable receiver and transmitter, Set frame format: 8data, 2 stop bit. For the above methods used for serial communication there was no much difference except that during the operation instead of using the serial monitor the bluetooth module was used to establish the communication and the phone acted as the serial monitor where commands were being given. For this project I used both regular communication sending commands by pressing a pre configured button and also using voice commands. 
Main methods used for wheels movement:
void moveForward(), void moveBackwards(), void turnRight(), void turnLeft(), and stop(); all these are called in main when a corresponding command is given. Check the appendix for better understanding. Then this respective method in turn calls the sub functions which are actually manipulating the wheels. One is the frontRightForward() function: one pin portb to one and the other to zero. Which is equivalent to setting one pin ground and the other to VCC or certain voltage. Each wheel has such a function and the names of such functions correspond to the position each wheel holds on the car.



             
## Experiment Methods

### Experiment 1:

![image](https://user-images.githubusercontent.com/111912353/227050748-e3b2ea50-cd5c-47a7-a4dd-73b0cda78fbc.png)

Figure 9: Initial setup during the the 
The initial setup was programmed using the arduino ide, but since we had to use the c program and little experience the motor shield driver got rid of it. One of the problems was that one of the wheels was not moving. And I could figure out the problem, however after dismantling it I realized it possibly because of the power. 
### Experiment 2;

![image](https://user-images.githubusercontent.com/111912353/227050796-26fbee39-b222-4aa5-bd90-7d17c23cefc4.png)

Figure 10: microcontroller with the ultrasonic sensor
Here I was testing the ultrasonic separately but unfortunately it never worked. With time running out I decided to pivot to a car that can only be controlled via bluetooth without the obstacle avoidance. Nothing much changed since with humans in control the car cannot bump into anything. However obstacle avoidance functionality I thought was something cool to include as people are prone to distraction.
### Results

![image](https://user-images.githubusercontent.com/111912353/227050928-11e1e677-1033-4796-ab9b-91b56fa23270.png)

Figure 11: Final product
As you can see there are two bluetooth modules, I used both of them interchangeably. Also in this diagram I am using four 3.7v batteries.
Discussion of Results
The device works perfectly, every function works as expected, except the function that we decided we were not going to implement. The car can only function within the range of the bluetooth and as we know bluetooth is not the most reliable connection, that may need some improvement possible using the wifi instead. Also another improvement will be to add the ultrasonic sensor, Infrared sensor, which would help in making the car more independent as it would be able to avoid obstacles and also detect motion.
## Conclusion
This project was awesome to say the least, I enjoyed every bit of it. It was hard that is true but every time the wheel moves I feel a great joy. I learned how to use the l293d which I had never used before. Despite failing to get the hc-sr05 ultrasonic sensor i think i gained more experience on how to use it. When i used the shit register (SN74HC595N) at first in this class it was not clear, but since i had to reverse engineer the motor shield driver my of the former device decreased. All in all I think this project pushed me to love embedded systems more, despite being hard and sometimes unpredictable perhaps due to lack of experience.



## Acknowledgements
6.a) Datasheets

### Atmega328p datasheet on icon:
ATmega328P_Datasheet.pdf
DATA SHEET for motor shield driver:
https://home.csulb.edu/~hill/ee444/Lectures%20-%20Deprecated/08%20Adafruit%20Part%201%20SPI.pdf
6.b) Software libraries

Since I ended up getting rid of the ultrasonic sensor the intended library was not used but kept anyway, in case a need arises for future use.
https://github.com/jmherzog-de/HC-SR04-Ultrasonic-Sensor-Library


## References
Lab 5 code:
https://docs.google.com/document/d/1TTHMzjV-TslCExgoyJypNnkek76fGwU0Df2rlgL0y4I/edit
For ultrasonic functionality:
https://lastminuteengineers.com/arduino-sr04-ultrasonic-sensor-tutorial/
Bitwise Operation
[Bit by Bit operations (Bitwise) - ElectroSoftCloud (AND, OR, XOR...)](https://www.electrosoftcloud.com/en/bit-by-bit-operations-bitwise/)
for l293 schematic
http://wiki.sunfounder.cc/index.php?title=File:L293D_schematic.png 
https://mytectutor.com/l293d-motor-driver-shield-for-arduino/















## Appendix - Source Code
NOTE: Heads up some of the code is commented out since certain functionality was not implemented due to time. Most of the commented out code, when not a regular comment, belongs to the ultrasonic sensor, this was intended for obstacle avoidance but the sensor could not make any readings. 


/*
 * FinalProject_Embedded_System.c
 *
 * Created: 11/25/2022 2:56:59 PM
 * Author : fitwa
 * 

#include <avr/io.h>
#include <avr/interrupt.h>
#include <util/delay.h>
#include <string.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <avr/io.h>
#include <util/delay.h>
#include "hc-sr04.h"

#define F_CPU 16000000UL
#define FOSC 16000000 //clock speed
#define BAUD 9600
#define MYUBRR FOSC/16/BAUD-1


float distance = 0.00;
char str[20]; //create an empty string to store number
char voltage_buffer[50];

/*Serial communication initialization*/
void USART_Init(unsigned int ubrr)
{
	/*Set the baud rate*/
	UBRR0H = (unsigned char)(ubrr>>8);
	UBRR0L = (unsigned char) ubrr;
	
	/*Enable receiver and transmitter*/
	UCSR0B = (1<<RXEN0)|(1<<TXEN0);
	
	/*Only 1 stop bit but 8 datat No parity*/
	UCSR0C = (0<<USBS0)|(3<<UCSZ00);
	
}



unsigned char USART_Receive()
{
	/* Wait for data to be received */
	
	while ( !(UCSR0A & (1<<RXC0)) )
	{
		/*double distance = ultra_distance();
		char str[10];
		sprintf(str, "%d", (int)distance);
		
		usart_print(str);
		if(distance < 10.00 && distance > 0.93)
		{
			turnRight();
			distance=ultra_distance();
			
			if(distance>=10.00)
			{
				stop();
				
			}
		}
		*/
		
		
		distance = get_dist();
		_delay_ms(100);
		//sprintf(str, "%f", distance);//make the number into string using sprintf function
		//dtostrf(get_dist(),4,3,str);
		//sprintf(voltage_buffer, "v=%s V \n", str);
		
		if(distance <= 10.00) //still needs some work, the get distance didnot work as expted
		{
			turnRight();
		}
		
		//this to help trcp
		if(distance > 10.00 && distance < 40.00) //track the person make sure the person in range of 10 and 40
		{
			moveForward();
		}
		else
		{
			stop();
		}
		
		
		dtostrf(distance, 2, 2, str);/* distance to string */
		strcat(str, " cm   \n");	/* Concat unit i.e.cm */
		//_delay_ms(100);
		//_delay_ms(100);
		
		//usart_print(str);
		

	}
	/* Get and return received data from buffer */
	return UDR0;
}


char* Usart_Read()
{
	char data[20];
	int i=0;
	while(i<5)
	{
		data[i]=USART_Receive();
		i+=1;
	}
	return data;
}


void USART_Transmit(unsigned char data)
{
	/* Wait for empty transmit buffer */
	while ( !( UCSR0A & (1<<UDRE0)));
	/* Put data into buffer, sends the data */
	UDR0 = data;
}

void usart_print(char data[])
{
	int i=0;
	while(data[i]!=NULL)
	{
		USART_Transmit(data[i]);
		i=i+1;
	}
}

/*Interrupt setup */
//initializing interrupt pin for ECHO on Ultrasonic :
/*void initInterruptPins(void){
	//for below code: Both the use of PCMSK1 and PCIE1 is because it's in group 1 out of 0, 1 and 2 ;-)
	DDRC   &= ~(1 << PINC0); //ECHO ON PC0
	PCMSK1  =  (1 << PCINT8); //PCMSK1 =  (1 << PCINT8),PCMSK1 |=  (1 << PCINT8); "=" is used instead of "|=" to hard set hard set PCMSK1 to avoid worrying about the previous state in PCMSK1
	PCICR  |=  (1 << PCIE1);
	ADCSRA |=  (1 << ADEN);
	
}
*/



/*device movement methods*/
void moveForward()
{
	stop();
	frontLeftForward();
	frontRightForward();
	backLeftForward();
    backRightForward();
}
void moveBackwards()
{
	stop();
	
	frontLeftBackward();
	frontRightBackward();
	backRightBackward();
	backLeftBackward();
}


/*manipulating individual wheels */
void frontLeftForward()////////////////////////
{
	PORTD |=  (1<<PORTD7);
	PORTD &= ~  (1<<PORTD6);
}

void frontLeftBackward()
{
	PORTD &= ~  (1<<PORTD7);
	PORTD |=  (1<<PORTD6);
}


void backLeftForward()/////////////////////////
{
	PORTB |=   (1<<PORTB2);
	PORTB &= ~ (1<<PORTB1);
}


void backLeftBackward()
{
	PORTB &= ~ (1<<PORTB2);
	PORTB |=  (1<<PORTB1);
}

void frontRightForward()//////////////////////////
{
	PORTD |=   (1<<PORTD3);
	PORTD &= ~ (1<<PORTD2);
}

void frontRightBackward()
{
	PORTD &= ~  (1<<PORTD3);
	PORTD |=  (1<<PORTD2);
}


void backRightForward() /////////////
{
	PORTD |=  (1<<PORTD5);
	PORTD &= ~ (1<<PORTD4);
}

void backRightBackward()
{
	PORTD &= ~ (1<<PORTD5);
	PORTD |=  (1<<PORTD4);
}


void turnRight()
{
	//frontRightBackward();
	frontLeftForward();
	backLeftForward();
	backRightBackward();
}

void turnLeft()
{
	stop();
	frontRightForward();
	backRightForward();
	//frontLeftBackward();
	backLeftBackward();
}




/*stopping functionality*/
void stop()
{
	//PORTB &= ~ 0b11110;
	PORTB &= ~ 0b110;
	PORTD &= ~ 0b11111100;
}

/*change angle*/
/*void changeAngle()
{
	/* 1. Set Fast PWM mode 14: set WGM11, WGM12, WGM13 to 1 */
	/* 3. Set pre-scaler of 8 */
	/* 4. Set Fast PWM non-inverting mode */
	/*TCCR1A |= (1 << WGM11) | (1 << COM1A1);
	TCCR1B |= (1 << WGM12) | (1 << WGM13) | (1 << CS11);*/
	
	/* 2. Set ICR1 register: PWM period */
	/*ICR1 = 39999;*/
	
	
//}

int main(void)
{
	USART_Init(MYUBRR);
	init_ultrasonic_sensor();
	
	//DDRB |= 0B011110;
	DDRB |= 0B110;
	//DDRB |= 0b0100;
	DDRD |= 0B11111110;
	
	
	
	PORTB &= ~  0b00000000;
	PORTD &= ~  0b00000000;
	
	//sei();									/* Enable global interrupt */
	//TIMSK1 = (1 << TOIE1);					/* Enable Timer1 overflow interrupts */
	//TCCR1A = 0;								/* Set all bit to zero Normal operation */
	
	char command=NULL;
	/* Offset for correction */
	//int offset = 800;
	

	
	
	
	while (1) {
		
		command= USART_Receive();
		
		
		
		
		
		if(command=='f')
		{
			moveForward();
			//USART_Transmit(command);
			
			
		}
		
		if(command=='b' )
		{
			moveBackwards();
			
		}
		
		if(command=='l' )
		{
			turnLeft();
			
		}
		
		if(command=='r' )
		{
			turnRight();
			
		}
		
		if(command=='s' )
		{
			stop();
			
		}


		
	}
}