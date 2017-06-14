# **Shooting projectiles**

Originally my code was used to get one projectile from an object to collide and hit another object, so as to simulate a 'player character' attacking an 'enemy character'. The code however needed to be adjusted to be able to handle images and particle effects, as well as being able to account for player movement and enemy movement on the hex grid map. To that end, we adjusted my code to better suit our needs.


    IEnumerator DoDetonate(bool destroy, Action explosionComplete)
{
            // Play particle systems and sound
            Explosion.Play();
            ExplosionAudio.Play();

            // Wait for explosion particle to finish
            yield return new WaitWhile(() => Explosion.isPlaying);

            // Stop particle systems
            Explosion.Stop();
            ExplosionAudio.Stop();

            // Call the explosionComplete delegate if it was supplied
            if (explosionComplete != null)
                explosionComplete();

            // Destroy the object is asked to
            if (destroy)
                Destroy(gameObject);
}


                   