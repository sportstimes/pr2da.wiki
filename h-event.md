#h-event

##Sample Markup

	<div class="h-event">
	  <h1 class="p-name">Microformats Meetup</h1>
	  <p>From 
	    <time class="dt-start" datetime="2013-06-30 12:00">30<sup>th</sup> June 2013, 12:00</time>
	    to <time class="dt-end" datetime="2013-06-30 18:00">18:00</time>
	    at <span class="p-location">Some bar in SF</span></p>
	  <p class="p-summary">Get together and discuss all things microformats-related.</p>
	</div>
	
Parses to the following JSON:

	{
	  "items": [
	    {
	      "type": [
	        "h-event"
	      ],
	      "properties": {
	        "name": [
	          "Microformats Meetup"
	        ],
	        "start": [
	          "2013-06-30 12:00:00"
	        ],
	        "end": [
	          "2013-06-30 18:00:00"
	        ],
	        "location": [
	          "Some bar in SF"
	        ],
	        "summary": [
	          "Get together and discuss all things microformats-related."
	        ]
	      }
	    }
	  ]
	}
	
## p-location

p-location is typically a physical address, optionally marked up with h-adr, for example:

	<p class="p-location h-adr">
	  <span class="p-street-address">17 Austerstræti</span>
	  <span class="p-locality">Reykjavík</span>
	  <span class="p-country-name">Iceland</span>
	</p>