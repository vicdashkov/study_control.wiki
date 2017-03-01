Welcome to the study_control wiki!
just testing some stuff please

    function get_user_subject()
    {
        $user_id = $_SESSION[user_id];
        $connection = Database::getInstance()->getConnection();

        $sql = "SELECT * FROM user_subjects WHERE user_id='$user_id'";

        $result = mysqli_query($connection, $sql);

        return $result;
    }