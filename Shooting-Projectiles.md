# **Shooting projectiles**

Originally my code was used to get one projectile from an object to collide and hit another object, so as to simulate a 'player character' attacking an 'enemy character'. The code however needed to be adjusted to be able to handle images and particle effects, as well as being able to account for player movement and enemy movement on the hex grid map. To that end, we adjusted my code to better suit our needs.

      public class FireBallParticle : MonoBehaviour
{
               public ParticleSystem Ball;
               public ParticleSystem Tail;
               public ParticleSystem Explosion;
               public AudioSource Shot;
               public AudioSource ExplosionAudio;
 
               public float DestinationProximity = 0.1f;

          public void MoveToDetonate(Transform target, float speed, Action moveComplete = null, Action explosionComplete = null)
    {
              StartCoroutine(DoMoveToDetonate(target, speed, moveComplete, explosionComplete));
    }

          public void Move(Transform target, float speed, Action destinationReached)
    {
              StartCoroutine(DoMove(target, speed, destinationReached));
    }

          public void Detonate(bool destroy, Action explosionComplete)
    {
              DoDetonate(destroy, explosionComplete);
    }
}
}                     