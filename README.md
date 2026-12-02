"""
This is a small, helpful script to calculate your approximate GitHub activity score.
"""

def calculate_activity_score(days, repo_count):
    """Calculates a simple activity score based on days and repositories."""
    # Base score per repository
    repo_points = 50 * repo_count
    
    # Score based on 'days of commitment'
    day_points = 10 * days
    
    # Combine with a fun activity bonus
    total_score = repo_points + day_points + 100
    
    # Return the score
    return f"🚀 Amazing! In {days} active days with {repo_count} repositories, your GitHub activity score is approximately: {total_score} points!"

# Define sample data
my_active_days = 20
my_public_repos = 3

# Execute the calculation
result = calculate_activity_score(my_active_days, my_public_repos)
print(result)

