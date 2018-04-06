### Application Briefing

A client needs an API where he can aggregate his website statistics. This API needs to be as
lightweight and flexible as possible. We&#39;d like you to put this together from scratch, so no
frameworks please!

IE: Client makes request to fetch data for visits to his website for the current month. This data is
then pulled from various databases/services to aggregate data. The result is then returned to
the client.

**EG Response:**

{&quot;error&quot;: false, &quot;message&quot;: &quot;&quot;, data: [&quot;Google Analytics&quot; : 150, &quot;Positive Guys&quot;: 5000]}

**Development Requirements**
* Must be able to support multiple sources at once. It needs to be as simple as possible to
install a new source.
*  Must be able to handle a wide variety of API methods.
*  Must gracefully handle errors.
*  This project is designed as infrastructure rather than fully fleshed application. Your
implementation should just show the process you would follow and the architecture
you would implement. You are welcome to create skeleton methods/classes, then
document the process that would happen in said method and return a static value (or
call next method, whatever).
*  Must return JSON. I hate XML :-)