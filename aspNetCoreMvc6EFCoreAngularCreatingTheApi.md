# Creating the API

return json in a controller 

    [HttpGet("api/trips")]
    public JsonResult Get() { return Json (new Trip() { Name = "Some trip" }); }

get errors too 

    [HttpGet("api/trips")]
    public IActionResult Get() { 
        // return BadRequest ("404");
        // return Ok (new Trip() { Name = "Some trip" }); 
        //return Ok (_repo.GetAllTrips());
        return Ok(Mapper.Map<IEnumerable<TripViewModel>>(results));
    }
 
Rest Client: [postman](http://getpostman.com).

Move from Pascal to Camel casing

    services.AddMvc()
        .AddJsonOptions (config => config.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver());

post with object model bind, one can add default class route for controller `[Route("api/trips")]` at class level.  

    [HttpPost("api/trips")]
    // public IActionResult Post ([FromBody] Trip t) { 
    public IActionResult Post ([FromBody] TripViewModel tvm) { 
        var t = Mapper.Map<Trip>(tvm);
        if (ModelState.IsValid) return Created ($"api/trips/{t.Name}", t);
        return BadRequest (t.Name);
    }

Add validation attributes to the model data classes / view model classes, `[Required]`, `[StringLength]`. 

**AutoMapper**. Add package to project.json. Initialize this in _Configure_, and use it like above.

    Mapper.Initialize (config => config.CreateMap<TripViewModel, Trip>() );

try-ok-catch-log-badrequest. use a `ILogger<TController>`. 

[[<<|Building a Web App with ASP.NET Core, MVC 6, EF Core, and Angular]]