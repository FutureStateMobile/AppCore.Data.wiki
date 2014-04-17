The core PCL library [FutureState.AppCore.Data](https://github.com/FutureStateMobile/AppCore.Data/tree/master/FutureState.AppCore.Data) contains some extension methods for basic CRUD operations.

**Create**

    var jill = new StudentModel
        {
            Id = StudentJillId,
            FirstName = "Jill",
            LastName = "",
            Email = JillEmail,
            Courses = new List<CourseModel> { englishCourse },
        };

    _dbProvider.Create( jill );

**Read**

    IList<StudentModel> allStudents = _dbProvider.Query<StudentModel>().Select().ToList();
    StudentModel jill = _dbProvider.Query<StudentModel>().Where(s => s.Email == "JillEmail").Select().FirstOrDefault();

**Update**

    jill.Email = "JillNewEmail";
    _dbProvider.Update<StudentModel>(jill);

**Delete**  
*note: this is still a work in progress*

    // first flavor
    _dbProvider.Query<StudentModel>().Where( s => s.Email == "JillNewEmail" ).Delete();

    // second flavor
    _dbProvider.Delete<StudentModel>(s => s.Email == "JillNewEmail");